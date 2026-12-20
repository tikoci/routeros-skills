# Tunnels: OpenVPN, IPsec, VXLAN, WireGuard

<!-- cspell:ignore alives sas -->

Recipes for the tunnel rows of [the lookup](../SKILL.md#tunnels).
Placeholders: `<linux-ip>` and `<router-ip>` are the outer addresses,
`<linux-if>` the Linux interface toward the router, `<linux-user>` a
non-root user. Inner (tunnel) addresses are placeholders too; each recipe
says which ones must match and the prefix length the run used.

**Tested on.** RouterOS 7.25.3 x86_64 CHR (two of them); Linux tools from
Debian trixie (OpenVPN 2.6.14, wireguard-tools 1.0.20210914, strongSwan) in a
container on one CHR, run as root unless a step says otherwise. The second
CHR was one routed hop away, and the first CHR masqueraded the Linux host's
traffic toward it. That container's kernel had no ESP, GRE, IPIP or kernel
WireGuard (see
[routeros-container](../../routeros-container/references/privileges-and-kernel.md#interfaces-and-tunnels)),
which is why IPsec and WireGuard below run in user space.

## Contents

- OpenVPN: Linux client to `ovpn-server`
- OpenVPN: RouterOS client to a Linux server
- IPsec IKEv2 PSK with strongSwan (user-space ESP)
- VXLAN
- WireGuard (exploratory)
- Not run against RouterOS

## OpenVPN: Linux client to `ovpn-server`

**Needs.** `/dev/net/tun` and the interface privilege, or a tun that root
created for the user beforehand (below). The router's CA certificate. Linux
dials, so no listening privilege.

Addresses: `<tun-router-ip>` is the PPP profile's `local-address`,
`<tun-linux-ip>` the secret's `remote-address`; the client's tun came up
with `<tun-linux-ip>/24` in the run.

1. **RouterOS.** A CA and a server certificate, a PPP profile and secret,
   and the server:

   ```routeros
   /certificate/add name=ca common-name=ca key-usage=key-cert-sign,crl-sign
   /certificate/sign ca
   /certificate/add name=server common-name=<router-name> key-usage=digital-signature,key-encipherment,tls-server
   /certificate/sign server ca=ca
   /ppp/profile/add name=ovpn local-address=<tun-router-ip>
   /ppp/secret/add name=<user> password=<password> service=ovpn profile=ovpn remote-address=<tun-linux-ip>
   /interface/ovpn-server/server/add name=ou1 port=1194 protocol=udp mode=ip \
       certificate=server require-client-certificate=no auth=sha256 cipher=aes256-gcm \
       default-profile=ovpn disabled=no
   /certificate/export-certificate ca file-name=ca
   ```

   Copy `ca.crt` to the Linux host.

2. **Linux.** `auth.txt` holds the user on line 1 and the password on line 2
   (mode 600). The run's client config:

   ```text
   client
   dev tun
   dev-type tun
   proto udp
   remote <router-ip> 1194
   nobind
   ca ca.crt
   auth-user-pass auth.txt
   auth-nocache
   data-ciphers AES-256-GCM
   cipher AES-256-GCM
   auth SHA256
   route-noexec
   script-security 0
   connect-retry-max 1
   verb 3
   ```

   ```sh
   openvpn --config client.conf
   ```

3. **Verify.** The log ends with `Initialization Sequence Completed` and
   `Data Channel: cipher 'AES-256-GCM'`; `tun0` has `<tun-linux-ip>/24`;
   `ping <tun-router-ip>` answers. `/log/print where topics~"ovpn"` shows
   `<user> logged in`.
4. **Clean up.** Stop `openvpn`; remove the server, secret, profile, both
   certificates and the exported `ca.crt` file on the router.

**Gotchas.**

- **Set `cipher` as well as `data-ciphers`.** With `data-ciphers` alone the
  client verified the server, then stalled, and RouterOS logged
  `unknown cipher alg or key size` and `wrong OVPN data`
  ([exploratory block 3][ax-cipher]).
- **Server identity.** The run's client checked only that the server
  certificate chains to `ca.crt`. Pinning the server's role or name
  (`remote-cert-tls server`, `verify-x509-name <router-name> name`) is
  usual practice but wasn't run.
- **No privilege at run time.** As a plain user, `openvpn` connected and
  then failed at `Cannot ioctl TUNSETIFF tun: Operation not permitted`.
  Root can make a persistent tun for the user first:

  ```sh
  ip tuntap add dev ovpn0 mode tun user <linux-user>
  ip addr add <tun-linux-ip>/24 dev ovpn0
  ip link set ovpn0 up
  ```

  Then `<linux-user>` runs the same config with `dev ovpn0` and
  `ifconfig-noexec` in place of `dev tun` (keep `dev-type tun`). In the run
  that came up, and `curl -s -o /dev/null -w '%{http_code}' http://<tun-router-ip>/`
  through the tunnel printed `200` (WebFig). `ip link del ovpn0` afterwards.

**Source.** [transcript][a-ovpn] (as a plain user, as root, then on a tun
made for the user); [client config][a-ovpn-conf]; the PPP secret line is in
[tier-a.sh][a-ovpn-secret].

## OpenVPN: RouterOS client to a Linux server

**Clean, but the run's server is a lab fixture**, so no reusable recipe here.
`/interface/ovpn-client` (TCP 1194, `mode=ip`, `cipher=aes256-gcm`,
`auth=sha256`) connected to an `openvpn` 2.6 server on Linux
(`proto tcp-server`, `dev tun`, `topology subnet`, `data-ciphers AES-256-GCM`),
got a pool address, and pinged the server's tunnel address. The server used a
throwaway self-signed certificate and accepted any user and password, and the
client had `verify-server-certificate=no`. RouterOS's client always sends
`user` and `password`, so a real server needs an `auth-user-pass-verify`
script or plugin. A recipe waits for a run with server verification and real
authentication. [Transcript][a-ovsrv], [server config][a-ovsrv-conf].

## IPsec IKEv2 PSK with strongSwan (user-space ESP)

**Needs.** strongSwan's `charon` and `swanctl`; root, or the interface
privilege plus the port privilege (charon binds UDP 500 and 4500). The run
used the `kernel-libipsec` plugin, which does ESP in user space over a TUN
device (`ipsec0`), because that kernel refused ESP states
(`RTNETLINK answers: Protocol not supported`). Kernel ESP (strongSwan's
default on Linux) was not run against RouterOS. Linux initiated; the router
was passive.

**The plugin set.** `kernel-libipsec` exists only if strongSwan was built with
`--enable-kernel-libipsec`, and it still needs a network backend
(`kernel-netlink`)
([strongSwan docs](https://docs.strongswan.org/docs/latest/plugins/kernel-libipsec.html)).
The lab script preloaded the libraries for `random nonce openssl pem pkcs1
x509 pubkey revocation constraints kernel-libipsec kernel-netlink
socket-default vici` into `charon` (an image-specific workaround), and the
run's `charon` logged `created TUN device: ipsec0`. On a normal install,
strongSwan's static load list should select the same set: add
`load = random nonce openssl pem pkcs1 x509 pubkey revocation constraints kernel-libipsec kernel-netlink socket-default vici`
inside the `charon { }` block below
([plugin loading](https://docs.strongswan.org/docs/5.9/plugins/pluginLoad.html#_static_load_list)).
That line is an adaptation, not run. How a distribution package ships the
plugin wasn't checked. Either way, look for `created TUN device: ipsec0` in
`charon`'s log before going on.

`<router-subnet>` must contain an address on the router, for the ping (the
run put it on an empty bridge).

1. **RouterOS.**

   ```routeros
   /interface/bridge/add name=lo-test protocol-mode=none
   /ip/address/add address=<router-subnet-ip>/24 interface=lo-test
   /ip/ipsec/profile/add name=p1 hash-algorithm=sha256 enc-algorithm=aes-256 dh-group=modp2048
   /ip/ipsec/proposal/add name=p1 auth-algorithms=sha256 enc-algorithms=aes-256-cbc pfs-group=none
   /ip/ipsec/peer/add name=p1 address=<linux-seen-ip>/32 exchange-mode=ike2 profile=p1 passive=yes
   /ip/ipsec/identity/add peer=p1 auth-method=pre-shared-key secret=<psk> remote-id=address:<linux-ip>
   /ip/ipsec/policy/add src-address=<router-subnet> dst-address=<linux-ip>/32 tunnel=yes peer=p1 proposal=p1
   ```

   `<linux-seen-ip>` is the address the router sees Linux's packets come
   from: `<linux-ip>`, or a NAT's address if one is on the path (in the run,
   the masquerading CHR's). `remote-id` stays Linux's own address, its IKE
   identity.

2. **Linux.** `<dir>/strongswan.conf` (the run's, less its log settings):

   ```text
   charon {
     load_modular = no
     install_routes = no
     install_virtual_ip = no
     plugins { vici { socket = unix://<dir>/charon.vici } }
   }
   ```

   `<dir>/swanctl.conf` holds the PSK, so create `<dir>` with
   `umask 077` (or `chmod 700 <dir>` and `chmod 600` the file) before
   writing it. One setting per line: `local { auth = psk id = … }` on one
   line loaded no connection.

   ```text
   connections {
     r1 {
       version = 2
       remote_addrs = <router-ip>
       local_addrs = <linux-ip>
       proposals = aes256-sha256-modp2048
       local {
         auth = psk
         id = <linux-ip>
       }
       remote {
         auth = psk
         id = <router-ip>
       }
       children {
         r1 {
           local_ts = <linux-ip>/32
           remote_ts = <router-subnet>
           esp_proposals = aes256-sha256
         }
       }
     }
   }
   secrets {
     ike-r1 {
       secret = <psk>
     }
   }
   ```

   Start `charon` with `STRONGSWAN_CONF=<dir>/strongswan.conf`, then:

   ```sh
   export SWANCTL_DIR=<dir> STRONGSWAN_CONF=<dir>/strongswan.conf
   V=unix://<dir>/charon.vici
   swanctl --load-all --uri $V
   swanctl --initiate --child r1 --timeout 15 --uri $V
   ip link show ipsec0 && ip route add <router-subnet> dev ipsec0 src <linux-ip>
   ping -c3 <router-subnet-ip>
   ```

3. **Verify.** `swanctl` prints `IKE_SA r1[1] established`,
   `CHILD_SA r1{1} established`, `initiate completed successfully`, and
   `local host is behind NAT, sending keep alives` when there is NAT on the
   path. The ping answers. `swanctl --list-sas --uri $V` shows
   `INSTALLED` with packet counts both ways; the mode read
   `TUNNEL-in-UDP` in the run, with NAT on the path. Without NAT
   (untested), the
   [strongSwan docs](https://docs.strongswan.org/docs/5.9/plugins/kernel-libipsec.html)
   say `kernel-libipsec` still uses UDP 4500 unless
   `charon.plugins.kernel-libipsec.raw_esp = yes` (default `no`) on a
   platform that supports raw ESP.
   RouterOS logs
   `new ike2 SA (R)` and `peer authorized`.
4. **Clean up.** `swanctl --terminate --ike r1 --uri $V`, stop `charon`
   (`ipsec0` goes with it, and the route with the device), then remove the
   RouterOS policy, identity, peer, proposal, profile, address and bridge.

**Gotchas.**

- With `install_routes = no`, add the route to `ipsec0` yourself, as above.
  Charon's own routes (the default) also worked in an exploratory run: it
  put the route in table 220
  ([exploratory block 4][ax-ipsec]).
- RouterOS initiating to Linux wasn't tried.

**Source.** [transcript][a-ipsec] (a plain user's `charon` fails first:
netlink and routing rules are refused); [setup][a-ipsec-conf]; the identity
line is in [tier-a.sh][a-ipsec-id].

## VXLAN

**Needs.** The kernel's `vxlan` link type and the interface privilege (a
plain user got `RTNETLINK answers: Operation not permitted`). Neither side
initiates: each VTEP sends to the other's UDP 4789. `<vx-router-ip>` and
`<vx-linux-ip>` share a subnet (a /30 in the run).

1. **RouterOS.**

   ```routeros
   /interface/vxlan/add name=vx1 vni=42 port=4789
   /interface/vxlan/vteps/add interface=vx1 remote-ip=<linux-ip>
   /ip/address/add address=<vx-router-ip>/30 interface=vx1
   ```

2. **Linux.**

   ```sh
   ip link add vx1 type vxlan id 42 remote <router-ip> local <linux-ip> dstport 4789 dev <linux-if> &&
     ip addr add <vx-linux-ip>/30 dev vx1 &&
     ip link set vx1 up &&
     ping -c3 <vx-router-ip>
   ```

   If `ip link add` fails (say a `vx1` already exists), stop there, as the
   lab script did: don't configure or delete an interface the test didn't
   create.

3. **Verify.** The ping answers; `ip neigh show dev vx1` has
   `<vx-router-ip>` `REACHABLE`; `ip -s link show vx1` counts RX and TX.
4. **Clean up.** `ip link del vx1` if the test created it; remove the
   RouterOS address, VTEP and interface it added.

**Gotchas.**

- **Through the lab's masquerade it failed.** The routed run sent VXLAN
  through the first CHR's `/app` masquerade to the second CHR. The far
  router learned the Linux MAC at the masquerading router's address and sent
  there, so no reply reached Linux. It worked after a `srcnat action=accept`
  rule for that pair, placed ahead of the masquerade, and after removing the
  UDP 4789 connection-tracking entries for the Linux → far-router flow: Linux
  picks VXLAN source ports from a hash of the inner frame, so the old NATed
  entries stayed alive. Then `/interface/vxlan/fdb/print` on the far router
  listed the Linux MAC at `<linux-ip>`. Details in
  [routeros-container](../../routeros-container/references/privileges-and-kernel.md#reaching-other-routers-from-an-app).

**Source.** [transcript, same link][a-vxlan] and [routed, through the
masquerade then past it][a-vxlan-peer]; [Linux side][a-vxlan-sh]; [why the
stale entries lived][ax-vxlan].

## WireGuard (exploratory)

Kernel WireGuard wasn't available in the lab, so this used `wireguard-go`
(built from upstream tag 0.0.20250522) as root, with `wg` for keys and peer
settings. Not repeated by a script. `<wg-router-ip>` and `<wg-linux-ip>`
share a /30.

- RouterOS: `/interface/wireguard/add name=wg1 listen-port=13231`, an
  address `<wg-router-ip>/30`, and a peer with the Linux public key and
  `allowed-address=<wg-linux-ip>/32`.
- Linux: `wireguard-go wg1`, then
  `wg set wg1 private-key <file> peer <router-pubkey> endpoint <router-ip>:13231 allowed-ips <wg-subnet>/30 persistent-keepalive 5`,
  `ip addr add <wg-linux-ip>/30 dev wg1`, `ip link set wg1 up`.
- Result: ping answered; `wg show` had a recent handshake and bytes both
  ways. No NAT was on the path (the accept rule from VXLAN was in place).
- As a plain user on a tun root made for it, `wireguard-go` failed:
  `failed to set MTU of TUN device: operation not permitted`.

[Exploratory block 5][ax-wg] ([build tag][ax-wg-build]).

## Not run against RouterOS

- **ZeroTier.** In the lab, `zerotier-one` as root came `ONLINE` and made
  its tap after `join`, on a network that never sent a configuration. That
  is not peering. RouterOS's ZeroTier is in
  [routeros-zerotier](../../routeros-zerotier/SKILL.md).
- **PPP sessions** (SSTP, L2TP, PPTP, PPPoE). They need `/dev/ppp`, which
  the measured unprivileged RouterOS container lacked
  ([routeros-container](../../routeros-container/references/privileges-and-kernel.md#devices-and-namespace-settings));
  no session was tried anywhere.
- **GRE, IPIP, 6to4, VLAN, L2TPv3.** That container's kernel had no such
  link types, so nothing ran against RouterOS. On a host that has them they
  are ordinary `ip link`/`ip l2tp` work, untested here.
- **EoIP** has no mainline Linux driver; see
  [routeros-proprietary-protocols](../../routeros-proprietary-protocols/SKILL.md).
- OpenVPN TAP mode, IPv6 tunnels, kernel ESP, kernel WireGuard, WireGuard
  through a masquerade, and RouterOS initiating IPsec or WireGuard to Linux.

[a-ovpn]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a.txt#L166-L229
[a-ovpn-conf]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-a-ctr.sh#L376-L424
[a-ovpn-secret]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-a.sh#L420-L428
[ax-cipher]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a-exploratory.txt#L75-L83
[a-ovsrv]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a.txt#L231-L253
[a-ovsrv-conf]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-a-ctr.sh#L425-L466
[a-ipsec]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a.txt#L255-L312
[a-ipsec-conf]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-a-ctr.sh#L481-L571
[a-ipsec-id]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-a.sh#L466-L469
[ax-ipsec]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a-exploratory.txt#L84-L106
[a-vxlan]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a.txt#L314-L332
[a-vxlan-peer]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a.txt#L334-L367
[a-vxlan-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-a-ctr.sh#L572-L582
[ax-vxlan]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a-exploratory.txt#L38-L74
[ax-wg]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a-exploratory.txt#L119-L135
[ax-wg-build]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-a-exploratory.txt#L110
