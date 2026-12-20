# Services and Testing: DNS, RADIUS, btest, fetch, ICMP

Recipes for the service rows of [the lookup](../SKILL.md#services-and-testing).
Placeholders: `<linux-ip>`, `<router-ip>`, and `<linux-seen-ip>`, the address
the router sees Linux's packets come from (`<linux-ip>`, or a NAT's address
if one is on the path).

**Tested on.** RouterOS 7.25.3 x86_64 CHR, with the `user-manager` package
for RADIUS. Linux tools from Debian trixie (BIND `dig`, FreeRADIUS
`radtest`/`radclient`, curl, iputils `ping`, `traceroute`, `mtr`, Nmap 7.95;
centrs 0.2.0-next.33) in a container on another CHR, one routed hop from the
router, which masqueraded Linux's outbound flows. A plain user ran
everything except the raw-socket tools. Throughput numbers from the run mean
nothing: the CHRs had free licenses (1 Mbps upload per interface).

**Clean-up restores, it doesn't reset.** Print a menu before changing it and
set the recorded values back afterwards, as the run did; a router may
already serve DNS, run User Manager or require btest authentication.

## Contents

- DNS
- RADIUS authentication to User Manager
- RADIUS Disconnect to `/radius/incoming`
- Bandwidth test
- `/tool/fetch` from a Linux HTTP server
- WebFig answers
- Ping, traceroute, mtr
- Confirm service ports
- Not run

## DNS

1. **RouterOS.** Record `/ip/dns/print`. Remote requests open the
   resolver on every router address, IPv4 and IPv6, that the firewall
   allows. Unless the router is reachable only from the lab, first limit
   UDP and TCP 53 to `<linux-seen-ip>` in both `/ip/firewall` and
   `/ipv6/firewall` (not run).

   ```routeros
   /ip/dns/set allow-remote-requests=yes
   /ip/dns/static/add name=test.lab address=<router-ip>
   ```

2. **Linux.** `dig +short +time=3 +tries=1 @<router-ip> test.lab`
3. **Verify.** It prints `<router-ip>`.
4. **Clean up.** Remove the static entry; set `allow-remote-requests` back
   to the recorded value.

**Source.** [transcript][u-snmp-dns]; [setup][u-setup] (lines 79–81).

## RADIUS authentication to User Manager

1. **RouterOS.** Record `/user-manager/print`. The router entry's
   `address` is the client (NAS) address the request arrives from:

   ```routeros
   /user-manager/set enabled=yes
   /user-manager/router/add name=nas1 address=<linux-seen-ip> shared-secret=<secret>
   /user-manager/user/add name=<user> password=<password>
   ```

2. **Linux.**

   ```sh
   radtest -t pap <user> <password> <router-ip> 0 <secret>
   ```

3. **Verify.** `Received Access-Accept … from <router-ip>:1812`. A wrong
   password gets `Access-Reject` with
   `Reply-Message = "Username or Password wrong."`.
4. **Clean up.** Remove the user and router entry; set `enabled` back to
   the recorded value.

**Source.** [transcript][u-radius]; [commands][u-radius-sh]; [setup][u-setup]
(lines 95–100).

## RADIUS Disconnect to `/radius/incoming`

**Limited.** With the right secret the router answered
`Disconnect-NAK` with `Error-Cause = Unsupported-Extension`; with a wrong one
it didn't answer. That proves the listener and the secret check, not a
disconnect: there was no live session to end, and CoA wasn't sent.

```routeros
/radius/incoming/set accept=yes
/radius/add address=<linux-seen-ip> secret=<secret> service=login
```

```sh
echo "User-Name=<user>" | radclient -r 1 -t 3 -x <router-ip>:3799 disconnect <secret>
```

Use a test `<user>` with no live session on the router: the request asks
the router to end that user's session. Record `/radius/incoming/print`
first. Clean up: remove the `/radius` entry
and set `accept` back to the recorded value.

**Source.** [transcript][u-radius] (lines 170–175).

## Bandwidth test

btest is MikroTik's own protocol; centrs speaks it from Linux. The commands
are in the [centrs btest reference](https://github.com/tikoci/centrs/blob/main/commands/btest/README.md)
and [routeros-tikoci-centrs](../../routeros-tikoci-centrs/SKILL.md). Both
runs below turned authentication off on the server side, which lets anyone
who reaches it start a test and load the link: use a router or host
reachable only from the lab, or firewall the server to the test peer
(IPv4 and IPv6). What the run showed:

- **Linux as client** (`centrs btest client <router-ip> --protocol tcp|udp
  --direction receive|transmit`) against `/tool/bandwidth-server` with
  `authenticate=no`: all four combinations finished. Restore the recorded
  `authenticate` value afterwards.
- **RouterOS as client** (`/tool/bandwidth-test address=<linux-ip> …`)
  against `centrs btest server --no-authenticate` (centrs 0.2.0-next.33):
  TCP worked with `connection-count=1` in both directions. With
  `direction=receive` (the only direction tried), counts 2 and 20, and
  leaving the count unset (it reported 20), gave `status: test unsupported`
  ([centrs#653](https://github.com/tikoci/centrs/issues/653)). UDP worked
  both ways on the same link. Stop `centrs btest server` afterwards.
- **Through NAT, UDP `receive` with RouterOS as client failed.** Linux's
  data is a new flow, so it left with the NAT's address, and the router
  answered with ICMP port unreachable (`rx 0`). With a `srcnat
  action=accept` rule for that pair ahead of the masquerade it passed. See
  [routeros-container](../../routeros-container/references/privileges-and-kernel.md#reaching-other-routers-from-an-app).

**Source.** [Linux as client][u-btest-c], [RouterOS as client][u-btest-s],
[through NAT][u-btest-nat]; [server start][u-listeners] (line 149).

## `/tool/fetch` from a Linux HTTP server

1. **Linux.** `python3 -m http.server 8080 --bind 0.0.0.0` in a new
   directory holding only `file.txt`: anyone who reaches the port can read
   everything under it, with no login. `--bind <linux-ip>` narrows it to
   one address.
2. **RouterOS.** First check that `/file/print where name=file.txt`
   lists nothing, so clean-up can't remove a file of yours, then
   `/tool/fetch url=http://<linux-ip>:8080/file.txt dst-path=file.txt`
3. **Verify.** The reply has `status: finished` and `code: 200`; the
   server logs `"GET /file.txt HTTP/1.1" 200`; the file's contents on the
   router match what you served. The run read them through the API's
   `/file` print; from the CLI, `:put [/file/get file.txt contents]`
   prints them. The CLI checks in steps 2 and 3, and serving with
   `--bind` and `--directory`, come from a hand check on two 7.25.3 CHRs, 2026-12-20, no transcript.
4. **Clean up.** `/file/remove file.txt`; stop the server.

**Source.** [transcript][u-fetch], [server log][u-httplog]; [server
start][u-listeners] (line 150).

## WebFig answers

`curl -s -o /dev/null -w '%{http_code}\n' -m 5 http://<router-ip>/` printed
`200` with `/ip/service` `www` enabled. For links into WebFig views, see
[routeros-webfig](../../routeros-webfig/SKILL.md).
[Transcript][u-snmp-dns] (lines 157–158).

## Ping, traceroute, mtr

**Needs.** `ping` needs a raw socket, or ICMP datagram sockets for the
user's group (`net.ipv4.ping_group_range`). `traceroute -I` (ICMP) and
`-T` (TCP SYN) need a raw socket. `mtr` leaves the sockets to its helper
`mtr-packet`, which had `cap_net_raw=ep` in the run's Debian install, so a
plain user ran `mtr`.

```sh
ping -c2 -W2 <router-ip>
traceroute -n -I -q1 -w1 <router-ip>
traceroute -n -T -p 80 -q1 -w1 <router-ip>
mtr -n -r -c2 <router-ip>
```

**Verify.** Replies from `<router-ip>`; traceroute and `mtr` list each hop.
As a plain user with neither privilege, `ping` printed
`missing cap_net_raw+p capability or setuid?` and `traceroute` printed
`You do not have enough privileges to use this traceroute method.`

**Source.** [transcript][r-icmp] (plain user, then root); [commands][r-icmp-sh].

## Confirm service ports

To check which management services answer on a router you administer:

```sh
nmap -n -sS -p 22,80,179,8728 <router-ip>
```

The run ran this as root. As a plain user, Nmap said
`You requested a scan type which requires root privileges.`; Nmap's
capability-based mode (`--privileged`) wasn't tried. The run reported `22/tcp open ssh`, `80/tcp open http`, `179/tcp closed bgp` and
`8728/tcp open` on a default CHR. A TCP connect scan (`-sT`), which needs no
privilege, wasn't run. [Transcript][r-syn].

## Not run

RADIUS CoA or a disconnect of a live session; RouterOS as a RADIUS client
(`/radius`) against a Linux server; DNS over HTTPS; `/tool/fetch` over HTTPS;
Nmap `-sT`.

[u-setup]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L76-L112
[u-listeners]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-u-ctr.sh#L142-L158
[u-snmp-dns]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L136-L158
[u-radius]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L160-L175
[u-radius-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-u-ctr.sh#L183-L195
[u-btest-c]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L177-L190
[u-btest-s]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L219-L247
[u-btest-nat]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L375-L397
[u-fetch]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L274-L277
[u-httplog]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-u.txt#L372-L373
[r-icmp]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L92-L136
[r-icmp-sh]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/tier-r-ctr.sh#L267-L279
[r-syn]: https://github.com/tikoci/app-t3code/blob/6157baedaf88c6d4845227bc8b54f213fbdd1491/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-tier-r.txt#L165-L187
