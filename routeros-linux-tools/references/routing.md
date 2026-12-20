# Routing: BGP and OSPF with BIRD

Recipes for the routing rows of [the lookup](../SKILL.md#routing). Placeholders:
`<linux-ip>` is the Linux peer's address, `<router-ip>` the router's,
`<linux-as>` and `<router-as>` private AS numbers.

**Tested on.** RouterOS 7.25.3 x86_64 CHR (two of them); BIRD 2.17.6 from
Debian trixie, in a container on one CHR. Lab topology: the Linux host was on
the first CHR's container bridge; the second CHR was one routed hop away and
had a route back to the Linux subnet.

## Contents

- BGP: RouterOS dials BIRD
- BGP: BIRD dials RouterOS
- OSPFv2 with BIRD
- Not run

## BGP: RouterOS dials BIRD

**Needs.** BIRD as a passive peer. RouterOS connects to the port you give
it, so a plain user can listen on 1024 or above; listening on 179 needs the
port < 1024 privilege. On 7.25.3 a connection needs a `/routing/bgp/instance`
first (`connection/add` without one failed with `missing =instance=`).

1. **Linux.** `bird.conf` (one protocol per router; `multihop` when the
   router isn't on the same link):

   ```text
   router id <linux-ip>;
   protocol device {}
   protocol static s1 { ipv4; route <linux-prefix> blackhole; }
   protocol bgp r1 {
     local <linux-ip> port 1179 as <linux-as>;
     neighbor <router-ip> port 179 as <router-as>;
     multihop; passive;
     ipv4 { import all; export where proto = "s1"; };
   }
   ```

   ```sh
   bird -c bird.conf -s bird.ctl
   ```

2. **RouterOS.** The prefix to advertise is a route plus an address list
   named in `output.network`:

   ```routeros
   /ip/route/add dst-address=<router-prefix> blackhole
   /ip/firewall/address-list/add list=bgp-out address=<router-prefix>
   /routing/bgp/instance/add name=i1 as=<router-as> router-id=<router-ip>
   /routing/bgp/connection/add name=c1 instance=i1 local.role=ebgp \
       remote.address=<linux-ip> remote.port=1179 remote.as=<linux-as> \
       multihop=yes output.network=bgp-out
   ```

3. **Verify.** `/routing/bgp/session/print where established` lists the
   session, flagged `E - ESTABLISHED`, and lists nothing before it comes up
   (a hand check on two 7.25.3 CHRs, 2026-12-20, no transcript; the run read `established=true` from structured
   output), and
   `/ip/route/print where bgp` has `<linux-prefix>` via `<linux-ip>`. On
   Linux, `birdc -s bird.ctl show protocols` shows `Established` and
   `birdc -s bird.ctl show route all` has `<router-prefix>` with
   `BGP.as_path: <router-as>`.
4. **Clean up.** `/routing/bgp/connection/remove c1`, then the instance,
   address-list entry and route; `birdc -s bird.ctl down`.

**Gotchas.**

- With no `protocol kernel`, BIRD keeps learned routes in its own table
  (`unreachable` in `show route` in the run) and changes nothing in Linux.
  Exporting them to the kernel needs the interface privilege; that wasn't
  run for BGP (it was for OSPF, below).
- If NAT sits between the router and Linux, the router must use the address
  Linux is reachable at, and BIRD's `neighbor` must be the address the
  router's packets arrive from. In the run, the far router dialed the Linux
  address directly (it had a route; nothing NATed that direction).

**Source.** [transcript, RouterOS side][u-bgp] (instances at lines 109–112),
[sessions and routes][u-bgp-state], [BIRD's view][u-bird];
[bird.conf][u-birdconf].

## BGP: BIRD dials RouterOS

**Exploratory.** The same configuration without `passive`, BIRD listening
on 1179 and dialing the router's 179. The router's connection had
`remote.address` set to the address BIRD's packets came from (in the lab, the
container host's address, because the host masqueraded the container). Both
sides reached `Established` and exchanged prefixes. A plain user could do
this, since dialing out needs no privilege.
[Exploratory log, block 4][ux-bgp].

## OSPFv2 with BIRD

**Needs.** The same link as the router (OSPF hellos are link-local), a raw
socket for IP protocol 89, and the interface privilege if BIRD should
install routes. As a plain user, BIRD started but logged
`Socket error: socket: Operation not permitted` and declared the interface a
stub.

1. **RouterOS.** On the router sharing the link with Linux:

   ```routeros
   /routing/ospf/instance/add name=o1 version=2 router-id=<router-ip>
   /routing/ospf/area/add name=a0 instance=o1 area-id=0.0.0.0
   /routing/ospf/interface-template/add area=a0 interfaces=<router-if> type=broadcast
   ```

   The run also had a second router beyond it, in the same area on the
   routers' shared link, advertising a test prefix from a passive template
   (an empty bridge with `<far-prefix>`'s address). That is optional; it is
   what shows routes from beyond the neighbor reaching Linux. If you add
   it, the near router's template must cover the link to it as well
   (`interfaces=<router-if>,<router-to-far-if>`, as in the run).

2. **Linux.** As root (or with `CAP_NET_RAW` and `CAP_NET_ADMIN`):

   ```text
   router id <linux-ip>;
   protocol device {}
   protocol static s1 { ipv4; route <linux-prefix> blackhole; }
   protocol kernel k1 { ipv4 { import none; export where proto = "o1"; }; }
   protocol ospf v2 o1 {
     ipv4 { import all; export where proto = "s1"; };
     area 0 { interface "<linux-if>" { type broadcast; }; };
   }
   ```

   ```sh
   bird -c bird.conf -s bird.ctl
   ```

3. **Verify.** Wait up to a minute (the broadcast wait time is 40 s; the
   run waited 55 s). `birdc -s bird.ctl show ospf neighbors` shows `Full`;
   `/routing/ospf/neighbor/print` on RouterOS shows `state=Full` for
   `<linux-ip>`; `ip route show proto bird` lists the learned routes (and
   `<far-prefix>` if you set up the second router); RouterOS has
   `<linux-prefix>` via `<linux-ip>`.
4. **Clean up.** `birdc -s bird.ctl down`. BIRD removed its kernel routes
   as it exited in the run. Note `ip route show proto bird` before starting;
   afterwards, if a route the test added is still there, delete that route
   only, not every `proto bird` route. Then remove the RouterOS interface template,
   area and instance (and the second router's test items).

**Source.** [transcript][r-ospf] (the plain-user attempt first);
[bird.conf for the run][r-ospf-conf].

## Not run

- OSPFv3, BGP over IPv6, and BGP routes exported to the Linux kernel.
- BIRD listening on 179 (it needs the port < 1024 privilege; the run used
  1179).
- VRRP with `keepalived` against `/interface/vrrp`.

[u-bgp]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L105-L134
[u-bgp-state]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L300-L308
[u-bird]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L345-L356
[u-birdconf]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-u-ctr.sh#L122-L153
[ux-bgp]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u-exploratory.txt#L25-L46
[r-ospf]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L275-L338
[r-ospf-conf]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-r-ctr.sh#L339-L359
