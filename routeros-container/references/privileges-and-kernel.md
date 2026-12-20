# What a RouterOS container can do: privileges, kernel, networking, health

## Contents

- Where these facts come from
- Users and capabilities
- Devices and namespace settings
- Kernel features: links, tunnels, IPsec, PPP, qdiscs
- Rootless namespaces and cgroups
- `devices=`
- File capabilities and mounts
- Networking an `/app`: the masquerade and layer 2
- Protocols that worked from a container
- Health checks

## Where these facts come from

All of it was measured on **RouterOS 7.25.3, x86_64 CHR under KVM** (nested
virtualization), in December 2026, with a plain `alpine:3.22` container (once
unprivileged, once with `privileged=yes`) and an `/app` built from a Debian
image. A second CHR on a direct link served as the protocol peer. The probes,
transcripts and full write-up are public:
[tikoci/app-t3code `docs/research/2026-12-routeros-container-lab/`](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md)
(phase 1 capabilities, phase 2 health checks, phase 3 protocols in tiers U,
R and A).

arm64, 32-bit `arm` and physical routers were **not** measured. The kernel
is MikroTik's, so check a different architecture or major version before you
rely on a "not in the kernel" answer there.

## Users and capabilities

| Who | `CapEff` | Notes |
|---|---|---|
| root in the container | `3fffffffff` (all) | the same with and without `privileged=yes` |
| any non-root user | `0` | the same with and without `privileged=yes`. A binary with a file capability is the exception (below) |

- **Root is the lever, not privileged mode.** Root in an unprivileged
  container has every capability, like Docker's `--cap-add=ALL`, which is
  more than Docker's default root (`a80425fb`). Seccomp is still on
  (`Seccomp: 2`). `CapBnd` is full and `NoNewPrivs` is 0 for every user.
- `/container/shell <name> cmd="…"` runs as the image's user; add
  `user=root` (or any user name) to override it.
- Between two otherwise identical containers, `privileged=yes` changed only
  three things the probe read: `/dev` (22 → 414 entries),
  `net.ipv4.ping_group_range`, and `user.max_user_namespaces`. That is a list
  of what was seen, not of everything privileged mode does.

## Devices and namespace settings

| Setting | Unprivileged | `privileged=yes` | Docker default, for contrast |
|---|---|---|---|
| `/dev/net/tun` | present, mode 666 | present | absent |
| `/dev/kvm` | present (mode 600, root only) where the host exposes virtualization | present | absent |
| `/dev/ppp` | absent; root's `mknod c 108 0` is refused | seen once, root could open it | absent |
| `net.ipv4.ping_group_range` | `65534 65534` (only gid 65534 gets ICMP echo sockets) | `1 0` (none) | `0 2147483647` |
| `net.ipv4.ip_unprivileged_port_start` | `1024` | `1024` | `0` |

So in an unprivileged container a non-root process can't `ping` (unless its
gid is 65534) or listen below port 1024. In a privileged one no gid gets ICMP
echo sockets, so privileged mode makes `ping` worse, not better. A `ping`
that root marked with a file capability works for non-root in either case
(below).

## Kernel features: links, tunnels, IPsec, PPP, qdiscs

The container shares the router's kernel (`5.6.3` on 7.25.3 x86). As root:

| Works | Refused (`Unknown device type` / `Not supported`) |
|---|---|
| `vxlan`, `bridge`, `veth`, `xfrm`, `tun`, `tap` | `gre`, `gretap`, `ipip`, `sit`, `ip6tnl`, `vti`, `wireguard`, `vlan`, `macvlan`, `ipvlan`, `dummy`, `bond`, `geneve` |

- **No L2TP netlink family** (`ip l2tp show` → `Error talking to the
  kernel`).
- **No kernel IPsec.** The ESP algorithms are in `/proc/crypto`, but adding
  an ESP state is refused with `Protocol not supported`.
- **No kernel WireGuard.** `ip link add … type wireguard` is refused.
- **Tunnels that work run in user space over `/dev/net/tun`:** OpenVPN
  (client and server), strongSwan with `kernel-libipsec` (IKEv2 with a PSK,
  NAT-T), `wireguard-go`, and ZeroTier (`zerotier-one` came `ONLINE` and made
  its tap). VXLAN is the one kernel tunnel that worked.
- **No PPP device in an unprivileged container.** The kernel has PPP (char
  device 108), but `/dev/ppp` is absent and root's `mknod` is refused, so
  `pppd` and everything that starts it (`sstpc`, `xl2tpd`, `pppoe`, `pptp`)
  can't run there. Root could open `/dev/ppp` in a privileged container; no
  PPP session was tried. Otherwise run PPP clients in a VM.
- **Traffic control:** of the root qdiscs tried, only `pfifo` was accepted
  (daemon-made devices showed `pfifo_fast`). `htb`, `prio`, `sfq`, `fq_codel`,
  `tbf`, `netem` and `cake` give `Specified qdisc not found`, so delay, loss
  and rate emulation belong in RouterOS queues, not in the container.
  Ingress and `clsact` qdiscs, filters and policing weren't measured.
- **`nft`** works as root in the container's own namespace (table, chain,
  rule).
- A root process can make a persistent tun **owned by another user**
  (`ip tuntap add dev <tun> mode tun user <user>`). That user's `openvpn`
  then attaches with `dev <tun>` and `ifconfig-noexec` and needs no
  capability. `wireguard-go` can't use one, because it sets the MTU at start.

## Rootless namespaces and cgroups

- A non-root user can `unshare -U -r -n` and create a `veth` pair and a
  `tun` inside its own user and network namespace, with no capabilities.
- cgroup v2 is mounted read-write with `nsdelegate` (controllers `cpuset cpu
  io memory pids`); the container's processes sit in an `/init` child. Root
  can make child cgroups, enable `memory`/`pids` in them and set limits
  there. Rewriting the container's own `memory.max` at its cgroup root,
  even with its current value, was refused for every user, root included
  (other limit files weren't tried).

## `devices=`

`/container` and `/app` `devices=` pass through the router's **PCI or SCSI
hardware** (completion lists items like `0000:00:0d.0` or `1:0:0:0`), not
Docker-style `--device /dev/...` nodes. It can't grant `/dev/ppp` or
`/dev/net/tun`. On the CHR, no device could actually be passed: the unused
VGA was refused as `ambiguous value of device`, and a SCSI DVD was stored as
`1:0:0:0:0:0:0`, after which every start failed with `could not acquire
devices`. Setting `devices=` on a running container restarts it. On an
`/app`, `/app/set devices=` keeps the app's volumes (unlike `/app/set
yaml=`, which wipes them on 7.25.x).

## File capabilities and mounts

- Because `CapBnd` is full and `NoNewPrivs` is 0, a binary that root marks
  with `setcap` (on the container's root filesystem) runs with that
  capability for a non-root user. Tested: `ping` with `cap_net_raw+ep`, and
  `tcpdump`, `arp-scan` and `ndisc6` with `cap_net_admin,cap_net_raw+ep`
  (whether those three need `cap_net_admin` wasn't isolated). The
  capabilities survived a container restart.
- The `/app` volume tested was mounted **`nosuid`**, which also turns off
  file capabilities: a copy there keeps its attribute but runs without it.
- A binary that gains a capability runs in secure-exec mode, where the
  loader ignores `LD_LIBRARY_PATH`. Tools that find their libraries that way
  fail.
- A file put into a container's root through RouterOS `/file` lands as
  `root:root` with mode `0666`. Anyone in the container can change it, so
  copy a script into a root-owned directory and check its hash before root
  runs it.

## Networking an `/app`: the masquerade and layer 2

- `/app` adds a dynamic `chain=srcnat action=masquerade
  in-interface=<app bridge>`. Flows the container opens to a router
  **beyond** the host leave with the host's address, so configure that
  router with the host's address wherever it checks the sender (RADIUS
  clients, a BGP or IPsec peer).
- Flows the far router opens toward the container (with a route to the
  app's subnet) keep the container's address, replies included. No
  `dst-nat` was needed for syslog, NetFlow, TZSP, MQTT, `/tool/fetch` or BGP.
- Two cases broke, for different reasons:
  - **btest UDP `receive`** with the far router as client: the container's
    data is a new flow, so it leaves with the host's address, and the far
    router answers it with ICMP port unreachable and counts nothing.
  - **VXLAN** to the far router: the far router learns the container's MAC
    at the host's address and sends its packets to the host's own UDP
    4789. They are new flows to the host, not replies, so the host keeps
    them.

  The fix for both is a static `chain=srcnat action=accept` from the
  container to that router, placed above the dynamic rule. VXLAN also needs
  the stale conntrack entries for UDP 4789 removed, because its source ports
  hash from the inner flow and keep the old entries alive. Whether the static rule stays above the
  dynamic one after the app is re-enabled was not tested.
- Traffic between the container and the host itself is not NATed.
- **Layer 2 is the app's bridge.** ARP, ND, MNDP/LLDP/CDP, DHCP, PPPoE
  discovery and OSPF hellos reach only the host. The host's discovery lists
  the container in `/ip/neighbor` from its MNDP (UDP, so any user can send
  it) or LLDP (a raw frame) announcements.

## Protocols that worked from a container

All against RouterOS 7.25.3. "Non-root" means a uid-1000 user in an
unprivileged container.

| RouterOS side | From the container | Took |
|---|---|---|
| `/snmp` (get/walk), `/ip/dns`, `/user-manager` (RADIUS), `/radius/incoming` (Disconnect), API, REST, WebFig, MAC-Telnet to the host, `/tool/bandwidth-server` | the usual clients | non-root |
| `/routing/bgp` | BIRD on a port ≥1024; RouterOS dials any `remote.port` | non-root |
| `/system/logging/action target=remote`, `/ip/traffic-flow`, `/tool/sniffer` streaming, `/iot/mqtt`, `/tool/fetch` | listeners on a port the router is told (≥1024 for non-root) | non-root |
| `/snmp` `trap-target` | a listener on UDP 162 (RouterOS has no trap port setting) | root |
| `/routing/ospf` | BIRD; reached Full with the host and learned routes from beyond it | root |
| ICMP, ARP, ND, DHCP discover, PPPoE discovery, live `tcpdump`, SYN scans | raw sockets | root |
| `/interface/ovpn-server/server` | OpenVPN client (UDP) | root, or non-root on a tun root made for that user |
| `/interface/ovpn-client` | OpenVPN server (TCP) | root |
| `/ip/ipsec` | strongSwan `charon` with `kernel-libipsec` | root |
| `/interface/vxlan` | `ip link add … type vxlan` | root |
| `/interface/wireguard` | `wireguard-go` | root |

RouterOS's OpenVPN server rejects a client that sets no `cipher` (`unknown
cipher alg or key size`), even with `data-ciphers` set.

## Health checks

RouterOS runs Docker-style checks:

- **Properties.** `/container` has `healthcheck-cmd`, `-interval`,
  `-timeout`, `-retries`, `-start-period` and `-start-interval`. An image's
  `HEALTHCHECK` is copied into `default-healthcheck-*` and runs while
  `healthcheck-cmd` is unset. The defaults are Docker's.
- **Status replaces `running`.** A container with a check goes
  `starting-with-healthcheck` → `healthy` / `unhealthy` (terse flag `H`),
  and `running` is never set: `where running` and a REST poll for
  `.running == "true"` miss it. Wait for `stopped` instead (see the REST
  gotchas in the skill). `/app` shows nothing of its health.
- **Timing differs from Docker.** Checks run every `start-interval` for
  the whole start period even after one passes. Failures inside the start
  period are ignored; only checks that failed from the start were measured,
  so whether an early pass ends that grace (as in Docker) is untested. `retries` failures in a row make the container unhealthy; one
  pass makes it healthy again.
- **Timed-out checks are not killed.** They pile up, so a check must bound
  itself (`curl -m`, or `timeout -k <grace> <limit>` where the image's
  `timeout` has `-k`: plain `timeout` sends only SIGTERM, which a command can
  ignore).
- **How the command runs.** A check runs like `/container/shell`, from
  outside the container, as the container's user, with umask `0000`.
  `CMD,<arg>,…` and `CMD-SHELL,<cmd>` are split at **every comma**, so a
  comma inside a shell command breaks it. A plain string runs through the
  shell as-is. `NONE` or an empty value turns the check off, including the
  image's.
- **What RouterOS reports.** `healthcheck-status` keeps the last result and
  about 1 KB of output. `/log` (`container,info`) gets only the transitions
  (`*** healthy`, `*** unhealty` — RouterOS's spelling).
- **Acting on it.** `stop-on-unhealthy=yes` stops the container; with
  `restart-policy=on-failure` RouterOS restarts it up to
  `restart-max-count`.
- **Changes restart the container.** Every health-check change measured
  restarted the container; each changed the command.

For `/app` YAML (`healthcheck:` is mapped; `restart:` and `container_name:`
are not), see the `routeros-app-yaml` skill.
