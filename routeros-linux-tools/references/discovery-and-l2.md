# Discovery and L2: ARP, ND, DHCP, PPPoE, neighbors, capture

Recipes for the discovery rows of [the lookup](../SKILL.md#discovery-and-l2).
Everything here works only on the router's own link. Placeholders:
`<router-ip>`, `<router-ll>` (the router's IPv6 link-local address on that
link), `<linux-if>` and `<router-if>` for the two ends of the link.

**Tested on.** RouterOS 7.25.3 x86_64 CHR. Linux tools from Debian trixie
(Debian's libnet-based `arping` package, `arp-scan`, `ndisc6`, Nmap 7.95,
tcpdump, TShark 4.4.19,
Python 3, centrs 0.2.0-next.33) in a container on that CHR, whose container
bridge was the shared link. Each tool ran as a plain user first (refused,
except MNDP) and then as root: [transcript][r].

## Contents

- ARP
- IPv6 neighbor discovery
- DHCP discover
- PPPoE discovery
- Announce Linux to `/ip/neighbor`
- Capture what the router announces
- Not run

## ARP

**Needs.** A raw socket. As a plain user, `arping` said
`UID/EUID 0 or capability CAP_NET_RAW required` and `arp-scan` couldn't open
the capture.

```sh
arping -c2 -w3 -i <linux-if> <router-ip>
arp-scan -I <linux-if> -q -t 300 -r 1 <subnet>/<len>
```

This is the libnet `arping` (Debian package `arping`), where `-i` names
the interface; iputils' `arping` takes `-I` instead.

**Verify.** `arping`: `2 packets transmitted, 2 packets received`.
`arp-scan`: a line with `<router-ip>` and the router's MAC.

**Source.** [transcript][r-l2]; [commands][r-l2-sh].

## IPv6 neighbor discovery

**Needs.** A raw ICMPv6 socket (a plain user got
`Raw IPv6 socket: Operation not permitted`).

```sh
ndisc6 -1 -r1 -w1000 <router-ll> <linux-if>
```

**Verify.** `Target link-layer address:` with the router's MAC, `from
<router-ll>`.

`rdisc6 -1 -r1 -w1000 <linux-if>` got no Router Advertisement in an
exploratory run, although `/ipv6/nd` advertised on all interfaces; the
link had only link-local addresses, and why wasn't looked into
([exploratory block 5][rx-rdisc6]).

**Source.** [transcript][r-l2].

## DHCP discover

**Needs.** A raw socket. This sends a DISCOVER and reads the OFFER; no lease
is taken. As a plain user, Nmap skipped the script
(`not running for lack of privileges`). The server below answers every
DHCP client on `<router-if>`, so use a link with no other clients, or skip
step 1 and probe a DHCP server the link already has. `<tag>` must be a
fresh value no object on the router carries yet
(`/ip/pool/print where comment=<tag>` and the same for the server and
network list nothing), since clean-up removes by it; the run generated
one per run ([lab script][r-tag]).

1. **RouterOS.**

   ```routeros
   /ip/pool/add name=p1 ranges=<first>-<last> comment=<tag>
   /ip/dhcp-server/add name=d1 interface=<router-if> address-pool=p1 lease-time=10m comment=<tag>
   /ip/dhcp-server/network/add address=<subnet>/<len> gateway=<router-ip> comment=<tag>
   ```

2. **Linux.** As root: `nmap -e <linux-if> --script broadcast-dhcp-discover`
3. **Verify.** `DHCP Message Type: DHCPOFFER` with an `IP Offered` from the
   pool, `Router: <router-ip>`, `Server Identifier: <router-ip>` and the
   lease time.
4. **Clean up.** Only if you ran step 1: remove what it added by its
   tag, as the run did, network first, then server, then pool
   (`/ip/dhcp-server/network/remove [find where comment=<tag>]` and the
   same for the other two).

**Source.** [transcript][r-dhcp].

## PPPoE discovery

**Needs.** A raw packet socket. Only discovery (PADI/PADO); a PPPoE session
needs `pppd` and `/dev/ppp`, not run.

1. **RouterOS.**
   `/interface/pppoe-server/server/add interface=<router-if> service-name=svc1 disabled=no`
2. **Linux.** Nmap 7.95's `broadcast-pppoe-discover` script threw
   `pppoe.lua:489: bad argument #2 to 'unpack' (data string too short)` on
   RouterOS's reply. A short Python sender worked: an `AF_PACKET` socket
   bound to ethertype `0x8863` sends a PADI (code `0x09`) to the broadcast
   MAC with an empty Service-Name tag and a Host-Uniq tag, then reads PADO
   frames (code `0x07`). [The script][r-padi-py] has the lab's interface
   name in `IF`; set it to `<linux-if>`.
3. **Verify.** A PADO from the router's MAC listing the service names
   (`''` and `svc1`) and the AC-Name (the router's identity).
4. **Clean up.** Remove the PPPoE server entry.

**Source.** [transcript][r-pppoe].

## Announce Linux to `/ip/neighbor`

RouterOS lists a Linux host that sends MNDP or LLDP on a discovery
interface. The run used one short Python sender for both
([the script][r-announce-py]). It sits in a shell variable in the lab
script and runs with `python3 -c`; it takes the kind (`mndp` or `lldp`),
the identity to announce and the Linux address as arguments. Three values
in it are the lab's: the interface name in `IF`, the LLDP system
description (`app-t3code tier R probe`) and the MNDP version (`tier-r`).
Change all three. Set `IF` to `<linux-if>`; for LLDP that also picks the
interface the frame leaves on.
For MNDP it only fills the advertised MAC and interface name: the broadcast
to `255.255.255.255` leaves by the host's route, so on a host with several
links make sure that route uses the test link.

- **MNDP**: a UDP broadcast to port 5678. Any user can send it. The packet
  layout is in [routeros-mndp](../../routeros-mndp/SKILL.md).
- **LLDP**: a raw `AF_PACKET` frame (ethertype `0x88cc`) to
  `01:80:c2:00:00:0e`, with chassis ID, port ID, TTL, system name, system
  description and a management address TLV. It needs a raw socket (a plain
  user got `PermissionError: [Errno 1] Operation not permitted`).

**Verify.** `/ip/neighbor/print` shows the identity sent and, in
`discovered-by`, the protocol sent (`mndp` or `lldp`). `platform=Linux`
comes only from the MNDP sender. The run sent both before printing and saw
one entry with `discovered-by=lldp,mndp`.

`/ip/neighbor/discovery-settings` decides which interfaces send and listen.
The run's router had `discover-interface-list=static`,
`protocol=cdp,lldp,mndp`, `mode=tx-and-rx` and `discover-interval=30s`
([settings][r-disc-settings]); this recipe and the capture below depend on
the link's interface being in that list. Linux `lldpd` and CDP from Linux
weren't run.

**Source.** [transcript][r-announce].

## Capture what the router announces

**Needs.** Capture rights on the interface (a raw socket). As a plain user,
`tcpdump` said `You don't have permission to perform this capture on that
device`.

```sh
timeout 32 tcpdump -ni <linux-if> -w disc.pcap 'ether multicast and not ip6'
tshark -r disc.pcap -T fields -e frame.protocols -e eth.src -e eth.dst
tshark -r disc.pcap -Y lldp -T fields -e lldp.tlv.system.name -e lldp.port.id
tshark -r disc.pcap -Y cdp  -T fields -e cdp.deviceid -e cdp.platform
```

**Verify.** One frame each of `mndp` (to `ff:ff:ff:ff:ff:ff`), `lldp` (to
`01:80:c2:00:00:0e`) and `cdp` (to `01:00:0c:cc:cc:cc`) from the router's
MAC, with its identity and `MikroTik` as the CDP platform. Capture for a
little longer than the router's `discover-interval` (30 s on the run's
router).

**Gotchas.**

- When root runs a `tcpdump` that drops privileges to a `tcpdump` user, an
  install without that user fails with `Couldn't find user 'tcpdump'`; the
  run passed `-Z root`.
- A copy of `tcpdump` with file capabilities (`cap_net_admin,cap_net_raw`)
  let a plain user open the interface, but captured 0 packets in its 5 s
  window, so that path isn't shown to work.
- Capturing on the router itself, and streaming to Linux over TZSP, is
  [routeros-sniffer](../../routeros-sniffer/SKILL.md).

**Source.** [transcript][r-capture]; [commands][r-capture-sh]; [file
capability run][r-caps]; [the tcpdump user][ux-tcpdump].

## Not run

A DHCP lease (`dhclient` or `udhcpc` against `/ip/dhcp-server`), a PPPoE
session, `lldpd` peering, CDP sent from Linux, RoMON (see
[routeros-proprietary-protocols](../../routeros-proprietary-protocols/SKILL.md)),
and live capture with `dumpcap` or `tshark -i`.

MNDP discovery and MAC-Telnet from Linux worked with `centrs discover` and
`centrs execute <mac> --via mac-telnet`
([transcript][u-centrs]); see
[routeros-tikoci-centrs](../../routeros-tikoci-centrs/SKILL.md),
[routeros-mndp](../../routeros-mndp/SKILL.md) and
[routeros-mac-telnet](../../routeros-mac-telnet/SKILL.md).

[r]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt
[r-tag]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-r.sh#L53
[r-l2]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L138-L163
[r-l2-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-r-ctr.sh#L280-L288
[rx-rdisc6]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r-exploratory.txt#L61-L70
[r-dhcp]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L226-L250
[r-pppoe]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L252-L273
[r-padi-py]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-r-ctr.sh#L209-L236
[r-announce]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L210-L224
[r-announce-py]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-r-ctr.sh#L186-L208
[r-disc-settings]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L18-L20
[r-capture]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L189-L209
[r-capture-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-r-ctr.sh#L289-L298
[r-caps]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L340-L379
[ux-tcpdump]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u-exploratory.txt#L48-L52
[u-centrs]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L192-L217
