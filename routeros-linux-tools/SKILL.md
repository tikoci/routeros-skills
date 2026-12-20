---
name: routeros-linux-tools
description: "Which Linux tool exercises, peers with or observes a RouterOS v7 feature, the RouterOS side to set, and what the Linux side needs. Use when: an agent with a Linux shell next to a router (workstation, VM, or a container, including one on RouterOS) wants to test or watch a RouterOS feature — BGP or OSPF with BIRD, OpenVPN, IPsec (strongSwan), VXLAN, WireGuard, SNMP walk or trap, syslog, NetFlow, MQTT, DNS, RADIUS, btest, /tool/fetch, ARP/ND, DHCP or PPPoE discovery, MNDP, LLDP/CDP, packet capture — or asks which tool to pair with a RouterOS menu, which side dials, or why a Linux peer fails (port below 1024, raw socket, missing kernel tunnel, NAT on the path). Each row says whether a lab run backs it."
---

# Linux Tools ↔ RouterOS Features

<!-- cspell:ignore tpd -->

A lookup for an agent with a Linux shell and a RouterOS v7 device. Start
from the RouterOS feature; the row gives the Linux tool and its role, what
the Linux side needs, and whether a run backs it. The feature links to a
recipe: both sides' commands, the result that shows it worked, and clean-up.

Use it to test, observe or peer with a router you administer or a lab CHR.
Checking a named feature on such a router is in scope (an SNMP walk, a DNS
query, confirming a service port answers). General network scanning and
inventory are not.

## Evidence labels

Unless a row says otherwise, the evidence is RouterOS **7.25.3 x86_64
CHR**, with Linux (a Debian trixie userland) in a container on that CHR and
a second CHR one routed hop beyond it. arm64, physical routers and other
RouterOS releases weren't covered. The label is for the exact exchange in
the row:

- **Clean**: a scripted run's transcript shows the result.
- **Exploratory**: an interactive session showed it; no script repeats it.
- **Limited**: the run failed, or showed less than the row's full name says.
- **Untested**: no run. Listed only to answer an obvious question.

"Needs" names the Linux privilege in general terms: an effective
capability held in the user namespace that owns the network namespace the
tool uses (so root in a container has it for the container's network only).
"Raw socket" means `CAP_NET_RAW`; "interface" means `CAP_NET_ADMIN`;
"port < 1024" means `CAP_NET_BIND_SERVICE`, or
`net.ipv4.ip_unprivileged_port_start` (default 1024) set at or below that
port. A plain user with no capabilities did everything else.

## Routing

| RouterOS feature | Protocol / port | Linux tool and role | Needs | Evidence |
|---|---|---|---|---|
| [`/routing/bgp`, RouterOS dials](references/routing.md#bgp-routeros-dials-bird) | BGP, TCP (Linux listens; 1179 in the run) | BIRD 2, passive peer | port < 1024 to listen on 179 | Clean |
| [`/routing/bgp`, Linux dials](references/routing.md#bgp-bird-dials-routeros) | BGP, TCP 179 on the router | BIRD 2, active peer | nothing | Exploratory |
| [`/routing/ospf` v2](references/routing.md#ospfv2-with-bird) | IP protocol 89, same link | BIRD 2, neighbor | raw socket; interface to install routes | Clean |
| `/routing/ospf` v3, VRRP | — | BIRD 2, `keepalived` | — | Untested |

## Tunnels

| RouterOS feature | Protocol / port | Linux tool and role | Needs | Evidence |
|---|---|---|---|---|
| [`/interface/ovpn-server`](references/tunnels.md#openvpn-linux-client-to-ovpn-server) | OpenVPN, UDP 1194 | `openvpn`, client | interface + `/dev/net/tun`, or a tun made for the user | Clean |
| [`/interface/ovpn-client`](references/tunnels.md#openvpn-routeros-client-to-a-linux-server) | OpenVPN, TCP 1194 | `openvpn`, server | interface + `/dev/net/tun` | Clean, lab fixture only |
| [`/ip/ipsec`, Linux initiates](references/tunnels.md#ipsec-ikev2-psk-with-strongswan-user-space-esp) | IKEv2 PSK, UDP 500/4500 | strongSwan `charon` + `swanctl`, initiator | interface; port < 1024; `kernel-libipsec` + `/dev/net/tun` | Clean (user-space ESP); kernel ESP Untested |
| [`/interface/vxlan`](references/tunnels.md#vxlan) | VXLAN, UDP 4789 | `ip link … type vxlan`, VTEP | interface; kernel `vxlan` | Clean |
| [`/interface/wireguard`](references/tunnels.md#wireguard-exploratory) | WireGuard, UDP (13231 in the run) | `wireguard-go` + `wg`, peer | interface + `/dev/net/tun` | Exploratory |
| `/zerotier` | ZeroTier | `zerotier-one`, member | interface + `/dev/net/tun` | Untested with RouterOS: see [routeros-zerotier](../routeros-zerotier/SKILL.md) |
| `/interface/sstp-*`, `l2tp-*`, `pptp-*`, `pppoe-*` sessions | PPP | `pppd`, `sstpc`, `xl2tpd`, `pppoe` | `/dev/ppp` ([absent in the measured container](references/tunnels.md#not-run-against-routeros)) | Untested |
| `/interface/gre`, `ipip`, `eoip`, `vlan` | — | `ip link`; EoIP has no mainline Linux driver | kernel support | Untested ([notes](references/tunnels.md#not-run-against-routeros)) |

## Monitoring

| RouterOS feature | Protocol / port | Linux tool and role | Needs | Evidence |
|---|---|---|---|---|
| [`/snmp`](references/monitoring.md#snmp-get-and-walk) | SNMP v2c, UDP 161 | `snmpwalk`, `snmpget`, manager | nothing | Clean |
| [`/snmp` `trap-target`](references/monitoring.md#snmp-trap) | SNMP v2 trap, UDP 162 | `socat`, receiver; `tshark` to decode | port < 1024 | Clean |
| [`/system/logging/action` `target=remote`](references/monitoring.md#syslog) | syslog, UDP (5514 in the run) | `socat`, receiver | port < 1024 only for 514 | Clean |
| [`/ip/traffic-flow`](references/monitoring.md#netflow-v9) | NetFlow v9, UDP (9995 in the run) | `nfcapd` + `nfdump`, collector | nothing | Clean |
| [`/iot/mqtt`](references/monitoring.md#mqtt) (`iot` package) | MQTT, TCP 1883 | `amqtt` broker; `mosquitto_pub`/`_sub` | nothing | Clean |
| `/ip/traffic-flow` IPFIX, SNMPv3, `snmptrapd` as trap receiver, syslog over TCP/TLS, MQTT over TLS | — | — | — | Untested |

## Services and testing

| RouterOS feature | Protocol / port | Linux tool and role | Needs | Evidence |
|---|---|---|---|---|
| [`/ip/dns`](references/services-and-testing.md#dns) | DNS, UDP 53 | `dig`, client | nothing | Clean |
| [`/user-manager`](references/services-and-testing.md#radius-authentication-to-user-manager) | RADIUS, UDP 1812 | `radtest`, NAS | nothing | Clean |
| [`/radius/incoming`](references/services-and-testing.md#radius-disconnect-to-radiusincoming) | RADIUS Disconnect, UDP 3799 | `radclient`, sender | nothing | Limited: `Disconnect-NAK` |
| [`/tool/bandwidth-server`, `/tool/bandwidth-test`](references/services-and-testing.md#bandwidth-test) | btest, TCP 2000 + UDP | `centrs btest client` / `server` | nothing | Clean; see [routeros-tikoci-centrs](../routeros-tikoci-centrs/SKILL.md) |
| [`/tool/fetch`](references/services-and-testing.md#toolfetch-from-a-linux-http-server) | HTTP (8080 in the run) | `python3 -m http.server`, server | port < 1024 only for 80 | Clean |
| [`/ip/service` www](references/services-and-testing.md#webfig-answers) | HTTP 80 | `curl`, client | nothing | Clean; browser use: [routeros-webfig](../routeros-webfig/SKILL.md) |
| `/ip/service` api, www (REST), ssh | API 8728, HTTP, SSH 22 | `centrs execute … /system/identity/print`, client | nothing | Identity read over API and REST Clean ([run](https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L192-L217)); SSH Limited (`auth/failed`: centrs SSH takes keys only, and no key was set up). See [routeros-tikoci-centrs](../routeros-tikoci-centrs/SKILL.md) |
| [ICMP to a router](references/services-and-testing.md#ping-traceroute-mtr) | ICMP echo, traceroute | `ping`, `traceroute -I`/`-T`, `mtr` | raw socket, or `ping_group_range` for `ping`; `mtr` uses its own helper | Clean |
| [Service ports on a named router](references/services-and-testing.md#confirm-service-ports) | TCP | `nmap -sS` | raw socket | Clean |
| RADIUS CoA, RouterOS as RADIUS client to Linux, DoH, HTTPS fetch | — | — | — | Untested |

## Discovery and L2

All of these work only on the same link as the router.

| RouterOS feature | Protocol / port | Linux tool and role | Needs | Evidence |
|---|---|---|---|---|
| [ARP](references/discovery-and-l2.md#arp) | ARP | `arping`, `arp-scan` | raw socket | Clean |
| [IPv6 ND](references/discovery-and-l2.md#ipv6-neighbor-discovery) | ICMPv6 NS/NA | `ndisc6` | raw socket | Clean; `rdisc6` got no RA (Exploratory) |
| [`/ip/dhcp-server`](references/discovery-and-l2.md#dhcp-discover) | DHCP, UDP 67/68 | `nmap --script broadcast-dhcp-discover` | raw socket | Clean (offer only, no lease) |
| [`/interface/pppoe-server`](references/discovery-and-l2.md#pppoe-discovery) | PPPoE discovery | a Python PADI sender | raw socket | Clean; Nmap 7.95's script fails |
| `/ip/neighbor` MNDP, MAC-Telnet | UDP 5678, UDP 20561 | `centrs discover`, `centrs execute --via mac-telnet` | nothing | Clean; see [routeros-mndp](../routeros-mndp/SKILL.md), [routeros-mac-telnet](../routeros-mac-telnet/SKILL.md) |
| [`/ip/neighbor` sees Linux](references/discovery-and-l2.md#announce-linux-to-ipneighbor) | MNDP; LLDP | a Python sender | nothing for MNDP; raw socket for LLDP | Clean |
| [What the router announces](references/discovery-and-l2.md#capture-what-the-router-announces) | MNDP, LLDP, CDP | `tcpdump`, then `tshark -r` | capture (raw socket) | Clean |
| DHCP lease, PPPoE session, `lldpd` peering, RoMON | — | — | — | Untested |

## Capture

| RouterOS feature | Protocol / port | Linux tool and role | Needs | Evidence |
|---|---|---|---|---|
| Traffic on a Linux interface | — | `tcpdump -w`, then `tshark -r` | capture (raw socket) | Clean ([example](references/discovery-and-l2.md#capture-what-the-router-announces)) |
| `/tool/sniffer` streaming | TZSP, UDP 37008 | `tshark -i udpdump`, receiver | nothing | Clean; recipe in [routeros-sniffer](../routeros-sniffer/references/tzsp-receivers.md#without-capture-privileges-udpdump) |

## When the Linux side runs in a RouterOS container

The lab ran Linux in a RouterOS container, so a few results are that
environment's: which kernel tunnels exist, `/dev/ppp`, what root and other
users may do, and the `/app` masquerade that changes the source address a
router beyond the host sees. Those facts live in
[routeros-container](../routeros-container/references/privileges-and-kernel.md);
read it before planning a test from inside a container. RouterOS-side NAT
and connection tracking are in [routeros-firewall](../routeros-firewall/SKILL.md).

## Related skills

- [routeros-sniffer](../routeros-sniffer/SKILL.md): router-side capture and TZSP.
- [routeros-tikoci-centrs](../routeros-tikoci-centrs/SKILL.md): API, REST, MNDP, MAC-Telnet, btest from the shell.
- [routeros-proprietary-protocols](../routeros-proprietary-protocols/SKILL.md): EoIP, RoMON and other MikroTik-only protocols.
- [routeros-tikoci-quickchr-cli](../routeros-tikoci-quickchr-cli/SKILL.md), [routeros-qemu-chr](../routeros-qemu-chr/SKILL.md): a disposable CHR to test against.

Evidence for every row: the [tikoci/app-t3code #7 lab](https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/README.md#phase-3-protocols-against-routeros-peers); each recipe links its transcript lines.
