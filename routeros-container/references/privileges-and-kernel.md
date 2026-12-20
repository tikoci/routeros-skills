# Privileges and Kernel Limits Inside a RouterOS Container

<!-- cspell:ignore unhealty -->

Detail for the `routeros-container` skill's "Privileges and Kernel Limits"
section. Each section ends with a link to its evidence.

**Scope.** Measured on RouterOS 7.25.3, x86_64 CHR (kernel `5.6.3`), with a
plain `alpine:3.22` container (unprivileged and `privileged=yes`), an `/app`
built from a Debian image, and a second CHR as a peer. arm64, 32-bit `arm`
and physical routers were not measured. The kernel is MikroTik's, so recheck
a "not in the kernel" answer on another architecture or major version.

## Contents

- Root, other users, and privileged mode
- Devices and namespace settings
- Interfaces and tunnels
- Reaching other routers from an `/app`
- Health checks

## Root, other users, and privileged mode

| Who | Capabilities (`CapEff`) |
|---|---|
| root in the container | all (`3fffffffff`), with or without `privileged=yes` |
| any other user | none, with or without `privileged=yes` |

- **To get root,** run the step with `/container/shell <name> user=root
  cmd="…"`. Without `user=`, the shell runs as the image's user.
- **Root here has more than Docker's default root.** It's like
  `--cap-add=ALL`, while seccomp stays on.
- **Privileged mode grants no capability.** Between otherwise identical
  containers it changed `/dev` (22 → 414 entries), `ping_group_range` and
  `user.max_user_namespaces`. That's the list of what was seen, not
  everything privileged mode might do.
- **A file capability gives another user raw sockets.**
  `CapBnd` is full and `NoNewPrivs` is 0, so a binary that root marks with
  `setcap` on the container's root filesystem keeps that capability for any
  user, across container restarts. Tested: `ping` with `cap_net_raw+ep`, and
  `tcpdump`, `arp-scan` and `ndisc6` with `cap_net_admin,cap_net_raw+ep`.
  Two limits:
  - The `/app` volume tested was mounted `nosuid`, which also ignores file
    capabilities, so mark a copy on the root filesystem, not on a volume.
  - A binary with a capability runs in secure-exec mode, where the loader
    ignores `LD_LIBRARY_PATH`. A tool that finds its libraries that way
    fails.
- **Treat uploaded files as writable by anyone.** A file put into the
  container through RouterOS `/file` lands `root:root` with mode `0666`.
  Before root runs it, copy it into a root-owned directory and check its
  hash.

Evidence: [phase 1 findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#findings),
[tier R findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#findings-tier-r).

## Devices and namespace settings

| Setting | Unprivileged | `privileged=yes` | Docker default |
|---|---|---|---|
| `/dev/net/tun` | present, mode 666 | present | absent |
| `/dev/kvm` | present where the host exposes virtualization, mode 600 (root only) | present | absent |
| `/dev/ppp` | absent; root's `mknod` is refused | present on one boot (root could open it), absent on an earlier one; what makes it appear is unknown | absent |
| `ping_group_range` | `65534 65534` | `1 0` | `0 2147483647` |
| `ip_unprivileged_port_start` | `1024` | `1024` | `0` |

What that means for a user other than root:

- It can't listen below port 1024.
- It can't `ping` unless its gid is 65534. In a privileged container no gid
  can, so privileged mode makes `ping` worse.
- It can open `/dev/net/tun`. Creating an interface on it in the
  container's network namespace still needs root (see "Interfaces and
  tunnels").
- It can create a `veth` pair and a tun in a new user and network namespace
  of its own (`unshare -U -r -n`), with no capability. Such a namespace
  can't reach the container's interface, and only creating the objects was
  tested, not running a protocol over them.

**`devices=` is not Docker's `--device`.** On `/container` and `/app` it
passes through the router's PCI or SCSI hardware (completion offers items
like `0000:00:0d.0`), not `/dev` nodes, so it can't add `/dev/ppp`. No device
could be passed on a CHR; it's untested on hardware. `/app/set devices=`
keeps the app's volumes.

Evidence: [phase 1 findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#findings).

## Interfaces and tunnels

The container shares the router's kernel, and it decides which interfaces
exist. As root:

| Works | Refused |
|---|---|
| `vxlan`, `bridge`, `veth`, `xfrm`, `tun`, `tap` | `gre`, `gretap`, `ipip`, `sit`, `ip6tnl`, `vti`, `wireguard`, `vlan`, `macvlan`, `ipvlan`, `dummy`, `bond`, `geneve`; no L2TP netlink; ESP states (`Protocol not supported`) |

What to use instead:

- **Tunnels run in user space over `/dev/net/tun`:** OpenVPN (client and
  server), strongSwan with the `kernel-libipsec` plugin, `wireguard-go`, and
  ZeroTier. VXLAN is the one kernel tunnel that worked.
- **Root can hand a tun to another user.** Root creates a persistent tun
  with `ip tuntap add dev <tun> mode tun user <user>`, gives it an address
  and brings it up (`ip addr add …`, `ip link set <tun> up`), and adds any
  routes the deployment needs. That user's `openvpn` then attaches with
  `dev <tun>` and `ifconfig-noexec`, which leaves the device alone, and
  needs no capability. The tun is expected to go with a container restart
  (not tried).
  `wireguard-go` can't use one, because it sets the MTU at start.
- **PPP needs a VM, or (untested) a privileged container.** Without `/dev/ppp`, `pppd` and the clients built on it
  (SSTP, L2TP, PPPoE, PPTP) can't run in an unprivileged container. A
  privileged container had `/dev/ppp`, but no PPP session was tried there.
- **Shape traffic on the router.** Of the root qdiscs tried, only `pfifo`
  was accepted. `htb`, `prio`, `sfq`, `fq_codel`, `tbf`, `netem` and `cake`
  give `Specified qdisc not found`, so there's no delay, loss or rate
  emulation inside the container. Limit rate with RouterOS queues; whether
  RouterOS can emulate a fixed delay or random loss wasn't checked.
  Ingress qdiscs, filters and policing weren't tried.
- **`nft` works as root** in the container's own namespace.

Evidence: [tier A findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#findings-tier-a).

## Reaching other routers from an `/app`

`/app` adds a dynamic `chain=srcnat action=masquerade in-interface=<app
bridge>` rule.

- **Far routers see the host's address.** Flows the container opens to a
  router beyond the host leave with the host's address. Configure that
  router with it wherever it checks the sender: RADIUS clients, BGP and
  IPsec peers.
- **Flows from a far router keep the container's address,** replies
  included, when that router has a route to the app's subnet. Syslog,
  NetFlow, TZSP, MQTT, `/tool/fetch` and BGP needed no `dst-nat`.
- **Traffic between the container and the host isn't NATed.**
- **Two cases break, and one rule fixes both.** Add a static
  `chain=srcnat action=accept` from the container to that router, placed
  above the dynamic rule. Whether it stays above after the app is
  re-enabled wasn't tested.
  - **btest UDP `receive`, with the far router as client.** The
    container's data is a new flow, so it leaves with the host's address.
    The router answers it with ICMP port unreachable.
  - **VXLAN to a far router.** The router learns the container's MAC at
    the host's address and sends to the host's own UDP 4789, which the host
    keeps. After adding the rule, also remove the conntrack entries for UDP
    4789. VXLAN's source ports hash from the inner flow, which keeps the
    stale entries alive.
- **Layer 2 ends at the app's bridge.** ARP, ND, DHCP, PPPoE discovery,
  OSPF hellos and MNDP/LLDP/CDP reach only the host. The host lists the
  container in `/ip/neighbor` if it sends MNDP or LLDP.

Evidence: [tier U findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#findings-tier-u),
[tier R findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#findings-tier-r),
[tier A findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#findings-tier-a).

## Health checks

RouterOS runs Docker-style health checks, with these differences:

- **Properties.** `/container` has `healthcheck-cmd`, `-interval`,
  `-timeout`, `-retries`, `-start-period` and `-start-interval`. An image's
  `HEALTHCHECK` goes into `default-healthcheck-*` and runs while
  `healthcheck-cmd` is unset. The defaults are Docker's. `NONE` or an empty
  value turns the check off, including the image's.
- **The state replaces `running`.** A container with a check goes
  `starting-with-healthcheck` → `healthy` / `unhealthy` and never sets
  `running`, so a `where running` filter or a REST poll for
  `running == "true"` misses it. `/app` shows nothing of its health.
- **Bound every check yourself.** A check that times out isn't killed, and
  timed-out checks pile up. Use `curl -m`, or `timeout -k <grace> <limit>`
  where the image's `timeout` has `-k` (plain `timeout` sends only SIGTERM,
  which a command can ignore).
- **Don't put commas in the command.** `CMD,<arg>,…` and `CMD-SHELL,<cmd>`
  are split at every comma. A plain string runs through the shell as is.
- **It runs like `/container/shell`:** from outside the container, as the
  container's user, with umask `0000`.
- **Cadence.** Checks run every `start-interval` for the whole start
  period, even after one passes (Docker switches to `interval` at the first
  pass), then every `interval`.
- **Failure counting.** Failures inside the start period are ignored
  (`within start period, ignore`), measured only with checks that failed
  from the start. Docker stops ignoring them after the first pass; whether
  RouterOS does is untested, so don't count on that grace once a check has
  passed. After the start period, `retries` failures in a row make the
  container unhealthy, and one pass makes it healthy again.
- **Reporting and acting.** `healthcheck-status` keeps the last result and
  about 1 KB of output. `/log` (`container,info`) gets only the transitions,
  spelled `*** healthy` and `*** unhealty` (RouterOS's spelling). `stop-on-unhealthy=yes` stops
  the container; with `restart-policy=on-failure`, RouterOS restarts it up
  to `restart-max-count`.
- **Every health-check change measured restarted the container.** Each of
  those changes included the command.

For `/app` YAML (`healthcheck:` is mapped; `restart:` and `container_name:`
are not), see the `routeros-app-yaml` skill.

Evidence: [phase 2 findings](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#phase-2-health-checks-7253-x86-chr).
