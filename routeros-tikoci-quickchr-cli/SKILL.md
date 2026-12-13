---
name: routeros-tikoci-quickchr-cli
description: "Answer a RouterOS question by asking RouterOS. quickchr boots a real, disposable MikroTik CHR router on the local machine under QEMU — no hardware, no cloud, gone when you remove it — and centrs drives it. Covers the shell path end to end: the add/start/stop/shutdown/remove lifecycle, getting the shell back (--no-wait; --bg does not), getting REST endpoints and credentials out of a machine, L2 links between two VMs, lab faults (pause, reset, link down, one-way drops), provisioning (device-mode, SSH key, NIC addresses) that applies at first boot and the set route after it, /app and containers on a CHR, and RouterOS 6 as a boot-only target. Pinned to quickchr 0.10.0. Use when: checking a claim or config against real RouterOS instead of guessing; needing a throwaway router for REST/CLI/API iteration; giving a shell script or CI job a router to talk to. For TypeScript harnesses that import the QuickCHR class, use routeros-tikoci-quickchr instead."
---

# CHR from the shell: quickchr CLI + centrs

quickchr ([`@tikoci/quickchr`](https://github.com/tikoci/quickchr), CLI + Bun/TS
library) downloads a MikroTik CHR image, boots it under QEMU, and hands you a
router. This skill is the **shell-first** path: you have a terminal, you want a
router to interrogate, and the answer will be quoted as shell + RouterOS
commands (e.g. in a `forum.mikrotik.com` reply). If you are writing a
`bun:test` harness that imports `QuickCHR`, use the
**routeros-tikoci-quickchr** skill instead — one scheme per task, never both.[^split]

Behavior below is pinned to **0.10.0**. Install with
`bun install -g @tikoci/quickchr@0.10.0`, or invoke
`bunx @tikoci/quickchr@0.10.0 <command>`. Check yours with
`quickchr --version`. Breaking changes from 0.6.0 through 0.10.0 are
noted inline below; the ones a script notices first are the port
numbers (8810, not 9100), borderless tables, and the keychain no longer
holding license credentials. Where an older release differs in a way
that can hurt you, the text says so inline; the rest of the version
history lives in the footnotes.[^pin]

One limit to keep in view: a CHR booted this way runs the **free**
license (`quickchr get <name>` shows `Level: free`), which MikroTik caps
at **1 Mbps upload per interface** — every other RouterOS feature is
unrestricted. Config, API and CLI grounding are unaffected; a throughput
or queue number measured here is the license talking, not the
feature.[^license]

## Host prerequisites and storage

Bun **1.4.3** or newer is the documented minimum (0.5.5+); the 0.10.0
package pins 1.4.4 in its `.bun-version`. Run `quickchr doctor` for missing
dependencies and install hints; it also reports the HTTPS egress proxy
and warns when only TCG acceleration is available.[^release055] The old
`start --install-deps` flag now errors; it never installed dependencies.
The CLI defaults to **qcow2**, requiring `qemu-img`; the library defaults
to **raw** unless `bootSize` implies qcow2. Extra disks also need
`qemu-img`.[^release052] Machines created on 0.9.0 or later boot without
QEMU's iPXE ROM, so they don't need the `ipxe-qemu` package; older
machines still do, because a snapshot taken with the ROM won't load
without it.[^release0710]

Storage admission checks the bytes the operation will write plus a
**2 GiB reserve** on each filesystem it uses, accounting for concurrent
operations. The old 10 GiB floor is gone. `QUICKCHR_STORAGE_RESERVE`
(or `storage-reserve`) adjusts the reserve; cache eviction precedes an
`INSUFFICIENT_DISK_SPACE` refusal. Cache limits now include packages and
partial downloads, so the first prune after upgrading can evict more
than before.[^release052] Since 0.6.0 a relative `QUICKCHR_DATA_DIR` is
refused with `STATE_ERROR`; use an absolute path.[^release060]

## Lifecycle: `add` is not `start`

```sh
quickchr add --name lab-a --version 7.24.4 --arch x86 --add-network user
quickchr start lab-a
quickchr exec lab-a "/system/resource/print"
quickchr stop lab-a
quickchr remove lab-a
```

- `add` only writes config (0s on a warm cache) and prints
  `quickchr start <name>` as its tip. **It never boots** — the single most
  common wrong assumption about this CLI.[^ground-add]
- `start` blocks until the guest is REST-ready, then prints the
  REST/SSH/WinBox endpoints (≈22–25s first boot, ≈11–20s restart,
  warm-cache HVF). `--no-wait` returns as soon as QEMU is
  running (next section). Under TCG software emulation expect minutes, not seconds — a
  sandboxed field lab saw ~4 min boots and a real `BOOT_TIMEOUT` at
  480s. Size harness timeouts from the slow end.[^ground-timings]
- **`start` on a name that does not exist creates it** — the
  one-command flow. A typo'd name therefore boots a factory machine on
  fresh ports instead of erroring, which after a failed start can look
  like your machine came back wrong. Check `quickchr list` before
  retrying a name. Since 0.5.1 the status says "created and started"
  ("created — not waiting for RouterOS" with `--no-wait`); resuming
  an existing machine says "started". Since 0.5.4 resuming boots the
  machine's recorded version without asking the network, so it works
  offline.[^release055] `--timeout-extra` applies to every start since
  0.7.0; on 0.6.0 it applied only when `start` created the machine
  (quickchr#291).
- **Names are case-insensitive** on every OS since 0.9.0: `start lab`
  starts a saved `Lab`, and `add Lab` next to `lab` is refused
  (`MACHINE_EXISTS`).
- `exec <name> <command…>` runs one RouterOS command over REST.
  `exec --help` lists `--via auto|rest|qga`, and **`qga` is narrower than
  it looks**: RouterOS only starts its guest agent for an **x86** CHR
  under **Linux KVM**. Under macOS HVF or TCG the port is presented but
  the x86 guest never opens it, so the exec times out; on an ARM64 CHR
  `--via qga` fails at once with `QGA_UNSUPPORTED`. Stay on REST unless you are on Linux/KVM with an x86 guest.
  `--via console` also works, though the help leaves it out
  (quickchr#459): it types the command on the serial console, about 11 s
  for a short command on KVM. Since 0.10.0 a command that opens an
  interactive view (`monitor-traffic` without `once`, the pager) fails
  `EXEC_FAILED`, and one that never ends (`/ping` without `count=`)
  times out with `BOOT_TIMEOUT`. quickchr then sends Ctrl-C, and the error
  says whether the prompt came back, didn't, or couldn't be confirmed; in
  the run behind this skill it came back and the next exec worked. **`remove` stops a running machine and deletes it**,
  disks included, without asking. Only for a leftover directory with no
  readable `machine.json` does it refuse with `MACHINE_RUNNING` while that
  directory's QEMU is alive (0.7.0+). `list` shows state and PIDs;
  `list --stats` adds each QEMU's CPU and memory (0.9.0+).[^ground-exec]
- **Scripts read `--json`.** Since 0.9.0 the read commands take it
  (`list`, `get`, `disk`, `networks`, `networks sockets`, …; `logs`
  stays plain text), and the
  tables are borderless with upper-case headers, so a script that matched
  the old `│` columns or `Name` headers breaks.[^release0710]
- **`stop` is a power cut**: SIGTERM to QEMU, then SIGKILL after 5s. It
  does not ask RouterOS to shut down, so unsaved guest state can be
  lost. That is fine for a disposable lab. For a graceful exit on
  RouterOS 7, `quickchr shutdown <name> [--timeout <s>]` sends
  `/system/shutdown` over REST, waits up to 10s by default
  (`QUICKCHR_SHUTDOWN_TIMEOUT`) for QEMU to exit, and falls back to a
  power cut it reports as "forced". On RouterOS 6 the REST request
  fails at once, so `shutdown` sits out the whole timeout and then
  cuts power ("forced", exit 0) — use `stop` there. Since 0.9.0, `stop`,
  `remove`, `clean` and `shutdown` wait for QEMU to exit after the SIGKILL;
  one still alive 5 s later fails with `PROCESS_FAILED` and a nonzero exit,
  and the machine is not marked stopped (or removed). A script must check
  the exit status, not assume teardown worked.
  Disks and credentials survive either way.[^shutdown]
- **`start --all`** starts every stopped machine in the background. It
  accepts only `--no-wait`, `--bg`/`--background`, `--accel`,
  `--timeout-extra`, `--[no-]secure-login` and `--no-identity`; any other option fails
  with `INVALID_ARGUMENT` rather than being silently dropped (0.5.0+).
  Start a machine by name to pass anything else.[^start-all]
- **Version selection**: `--version 7.24.4` pins; `--channel
  stable|long-term|testing|development` resolves the newest of a
  channel. Bare `quickchr --version` prints what each channel currently
  resolves to.[^ground-channel]
- **Ports are auto-allocated** in per-machine blocks of ten. Since 0.9.0
  the first machine on an empty host gets **8810** (REST 8810, SSH 8812),
  the next 8820, and so on through a list of IANA-unregistered ranges;
  before 0.9.0 blocks started at 9100, and machines created then keep
  them. Read the port from `quickchr list --json` or `inspect` rather
  than hard-coding one. `--port-base` overrides;
  `--forward name:host:guest/proto` adds extras, ranges included. A
  `--forward` with no host port goes to +9 of the block, then to a second
  block; +6..+8 are reserved on every OS.[^ground-ports]
- **Creating several at once** (`quickchr start a & quickchr start b &`)
  is safe: concurrent creations get distinct port blocks, an
  overlapping `--port-base` is refused with `PORT_CONFLICT`, and
  `stop`/`remove` wait for a `start` of the same machine in progress.
  A foreground `start` holds the machine until its VM exits, so they
  fail with `MACHINE_LOCKED` instead of waiting. (Before 0.5.0 both
  could pick the same block and one failed with `SPAWN_FAILED` —
  start them one at a time there.)[^ground-concurrent]
- **Pre-warm without booting**: `quickchr cache add --version 7.24.4
  --arch x86` resolves and downloads one image, no QEMU and no machine
  required. `cache key` prints `dir=/version=/arch=` for CI.[^ground-cache]
- **Never hand-edit `machine.json`** to change networks or options — it
  breaks boot. Everything is reachable through `add` flags.[^field]
- **Keep `QUICKCHR_DATA_DIR` short.** QEMU's monitor socket and every
  `dgram` link's sockets live under it, and macOS QEMU takes at most 103
  bytes for a socket path. A monitor path of 104 bytes or more makes
  `start` fail with `SPAWN_FAILED` ("UNIX socket path … is too long") on
  macOS. Since 0.10.0 a `dgram` link path of 104 bytes or more is refused
  when the link is created, on every host, Linux included.[^socket-path]

## Getting the shell back: `--no-wait`, not `--bg`

**`--bg` never returned early.** Background is already the default. The
flag only failed to select the foreground mode you did not ask for, and
`start` waited for REST-readiness either way. It is now deprecated:
it does nothing, and prints a warning on stderr. (On 0.4.8 it was
silently harmless.) Leave it out of scripts. `--fg`/`--foreground` is
the switch that does something.[^bg]

**`--no-wait`.** `start` returns once QEMU is running (about
2s), with state and ports already saved, and readiness is yours. centrs
0.1.8+ waits for it with a bound:

```sh
quickchr start lab-a --no-wait
centrs retrieve --quickchr lab-a /system/resource --wait 5m
```

It is refused (`INVALID_ARGUMENT`, nothing booted) when combined with
`--fg`, or with any provisioning flag. That includes provisioning that
`add` recorded and the first start has not applied yet, and since 0.10.0
the first boot of a machine with a planned DHCP client or `address=`
(next section). Provisioning runs against the booted guest, so that first
`start` has to wait. Later starts can use `--no-wait`.[^nowait]

On 0.4.8 there is no `--no-wait`: background `start` yourself
(`nohup quickchr start lab-a >lab-a.start.log 2>&1 &`) and poll
readiness with a bound, as in the next paragraph.

**Bound the wait.** `start` can fail outright — `MISSING_QEMU`,
`SPAWN_FAILED`, `BOOT_TIMEOUT` — and an unbounded `until` loop then
polls forever, which in CI is a hung job with no diagnostic. Size the
bound off the slow end (TCG minutes, not HVF seconds) and on timeout
print `quickchr list` plus the start log rather than just
exiting.[^ground-poll]

**A killed `start` does not stop the VM.** QEMU is spawned
`detached` (its own session), so even a harness that SIGKILLs the whole
process group leaves the guest booting — it comes up REST-ready with
nothing left to report it. Verified against both published releases:
group-SIGKILL 8s into a first boot took the VM down on **0.4.7**, and
left it running and REST-ready on **0.4.8** and later. So never infer "start
failed" from a killed CLI — check `quickchr list` and poll REST, and
`stop`/`remove` to clean up. If you are pinned below 0.4.8, that kill
*does* take the VM with it — upgrade rather than work around it.[^ground-bg]

**A `BOOT_TIMEOUT` cleans up after itself.** quickchr stops QEMU
first, then:[^boot-timeout]

- created by this `start` — removed;
- created by `add`, never booted — reset to the factory disk,
  `add`'s options kept;
- booted before (a restart) — preserved: retry with `start`.

On 0.4.8 and earlier the restart case was **removed** too, unless
`QUICKCHR_PRESERVE_ON_FAILURE=1` was set first — a slow boot deleted a
machine you had configured by hand. On 0.5.0 the flag still keeps the
first two cases for inspection.

## NIC order and the two-VM link

- Put `user` **first**: `--add-network user --add-network
  'socket::lab-link'`. quickchr reaches the guest through it (dynamic
  `10.0.2.15/24` on ether1): readiness, provisioning and every host
  port-forward go that way. Since 0.10.0 a first boot that waits (also
  the first boot after `clean`) refuses a `user` NIC listed later; it
  used to time out. A machine that has booted is not checked, since its
  disk may carry a DHCP client added by hand.[^ground-nic]
- **Any `--add-network` replaces the default NIC**, so name `user`
  yourself. Since 0.6.0 a waiting, non-provisioning `start` with no
  `user` NIC is refused up front (`INVALID_NETWORK`, nothing downloaded;
  0.5.x sat silent until the boot timeout). `--no-wait` boots it without
  waiting. Provisioning (`--secure-login`, packages, device-mode, …)
  needs a `user` NIC regardless and fails with `NETWORK_UNAVAILABLE`
  without one.[^release060] `--no-network` means no NIC at all (0.7.0+),
  and can't be combined with `--add-network`.[^release0710]
- **A real LAN becomes the default route (0.10.0)** once its lease binds. On a new machine
  with `user` plus `shared`, `bridged:<iface>` or `vmnet-*`, the first
  boot adds a DHCP client to each of those NICs at route distance 1, 2, …
  in NIC order, and moves ether1's client to distance 100. `list` shows
  the plan as `user,route-distance=100, shared,route-distance=1`, and
  `start` polls about 10 s, then prints the address or a warning that the
  client is still searching; until a lease binds, user mode at distance
  100 carries traffic. The plan is fixed when the machine is created and
  applies on its first boot (and again after `clean`), where `--no-wait`
  and `--frozen` are refused. `,dhcp=off`, given at creation, removes
  one NIC's client, so to keep 0.9's routing (only user mode routes) add
  it to **every** real NIC. `,dhcp=on` gives a `socket` or `tap` NIC a
  client too, and `,route-distance=<n>` / `,default-route=no` set the
  rest. `/app` ports forwarded through `user` are not yet checked on such
  a machine (quickchr#436); `,dhcp=off` on each real NIC restores the old
  routing if one stops answering. Like other provisioning, the plan needs
  RouterOS 7.20.8+: an older guest skips the automatic clients with a
  warning, and refuses `,dhcp=on`, a route option or `address=` with
  `PROVISIONING_VERSION_UNSUPPORTED`.[^dhcp-plan]
- **A static address at first boot (0.10.0):**
  `--add-network 'socket::lab,address=10.58.0.1/24'` adds that
  `/ip/address` and its connected subnet, with no default route or
  gateway, so two machines on one link can ping as soon
  as `start` returns. It is refused on `user` and inside
  `10.0.2.0/24`.[^dhcp-plan]
- **Other NIC options** follow the specifier after commas, fixed at
  creation: `speed=<Mbps>`, `duplex=full|half` (0.8.0; an LACP bond
  member needs both, or RouterOS gives it LACP key 0), and
  `capture=on|off`, `capture-dir=<path>` for a per-NIC pcap (0.8.0). A
  comma in the specifier itself is refused.[^release0710]
- **Changing NICs later (0.10.0):** on a **stopped** machine, `quickchr
  set <name> --add-network <spec>` adds a NIC last and `--remove-network
  etherN` removes one from the end; disks keep their names and other NICs
  their MACs. Before the first boot the new NIC gets the DHCP and
  `address=` plan. On a booted machine those options are refused, and the
  error names the RouterOS command to run instead (`/ip/address/add …`,
  `/ip/dhcp-client/add …`). Machines created before 0.8.0 are
  refused.[^dhcp-plan]
- On macOS, unprivileged `shared` and `bridged:<iface>` need a
  socket_vmnet daemon: run `quickchr networks create shared` (or
  `bridged:en0`) once **per network**. That step uses sudo and needs
  QEMU 7.2+; machines then attach without sudo. Since 0.6.0, without it
  they fail with `NETWORK_UNAVAILABLE` naming that command instead of
  falling back to native vmnet. Running quickchr as root still uses
  native vmnet.[^release060]
- For an L2 link between two VMs, prefer a **named socket**
  `socket::<name>`. It resolves through a registry entry, defaults to
  `dgram` (a unix datagram pair) off Windows, and on `dgram` **either
  machine may start first** — there are no listener/connector roles to
  get wrong. The Windows default, `listen-connect`, gets the same only on
  QEMU 8.0+ (next section).
  `start` prints the transport each link resolved to. Verified: two
  machines on one `socket::` link, started in arbitrary order, static
  `/24`s on ether2, ping 3/3 on a macOS host.[^ground-l2]
- The raw `socket:listen:<port>` / `socket:connect:<port>` pair is the
  ordering-sensitive form — a TCP pair where the **listener must start
  first**. Reach for it only when you need those explicit roles;
  `socket::<name>` exists to avoid the ordering problem. Since 0.8.0 the
  listener binds `127.0.0.1` only, so a peer on another host can't
  connect; use `tap`/bridged networking for a cross-host
  segment.[^ground-forms]
- A third machine on a two-machine link is refused **at `start`** (not
  at `add`), naming the two holders and pointing at `--mode mcast`.
  That refusal *is* the configuration check working.[^ground-third]

## Which transport: default `dgram`, opt-in `mcast`

`quickchr networks sockets create <name>` takes `--mode
dgram|listen-connect|mcast` and **prints the transport it created** —
believe the output, not the name. Default is `dgram` (unix datagram
pair, filesystem-confined, two machines) on macOS/Linux and
`listen-connect` (TCP pair) on Windows, which has no AF_UNIX datagram
socket. Since 0.8.0 a named `listen-connect` link on QEMU 8.0+ retries
from its connecting end, so either machine may start or restart first;
QEMU 7.2 and older, or a version quickchr can't read, keep the
listener-first order. `--mode mcast` is UDP multicast
`230.0.0.1` — the only N-way transport, and the only one that fails
silently.[^ground-sock]

**mcast works on Linux only.** Since 0.9.0 quickchr passes
`localaddr=127.0.0.1`, so the group is joined and sent on loopback
(`create` prints "on loopback"), not your LAN NIC, and a Linux host
firewall no longer drops it. A host-side listener has to join the group
on `127.0.0.1` too. Elsewhere:[^mcast]

- **macOS: no frames at all**, not even between two machines — QEMU's
  socket can't send there (tikoci/quickchr#167). quickchr warns on
  `networks sockets create --mode mcast`, and the setup wizard when you
  create or join one.
- **Windows: refused** — creating an mcast link, or `add`/a new `start`
  with one, fails `INVALID_NETWORK` naming `listen-connect`, and starting a
  machine already saved with one fails `NETWORK_UNAVAILABLE`;
  QEMU used to exit with `can't bind ip=…`.
- **Sandboxes that block unconnected UDP sends** (seccomp, some Linux CI)
  still fail silently: `sendto()` returns `EPERM` while the group join
  succeeds (tikoci/quickchr#169). The signature is interfaces up,
  addresses assigned, 100% loss, nothing logged.

Loopback confines quickchr's own joins and sends, not every receive: while
another process on the host has the same group joined on a LAN NIC, LAN
frames for that group still reach the members. Give an N-way link a group
of its own, or stay on `dgram` for two machines. After upgrading, stop
every member of an existing mcast link and start them together.

## Driving the router: `centrs --quickchr`

Once the machine is up, reads and writes go through centrs
([`@tikoci/centrs`](https://github.com/tikoci/centrs)) targeting the
machine by name — it resolves the endpoint through `quickchr inspect`,
so there is no credential plumbing:[^ground-drive]

```sh
centrs retrieve --quickchr lab-a /system/resource
centrs execute --quickchr lab-a --yes '/ip/address/add interface=ether2 address=198.51.100.1/24'
```

Reads need no flag; **writes refuse without `--yes`**
(`[usage/confirmation-required]`). One RouterOS statement per call.

Prefer it over `quickchr exec`: quickchr itself says so, in
`exec --help` and in a stderr tip on a bare `quickchr exec`
(suppressible with `QUICKCHR_NO_TIPS=1`; tips never touch stdout, so
`--json` stays parseable). `quickchr exec` is **a raw `/rest/execute`
pipe with no validation** — whatever you type is what RouterOS is asked
to run, and its output is screen-scraped text where centrs returns
typed JSON.[^ground-tips]

Need the raw endpoint instead — curl, or some other tool?
`quickchr inspect <name> --json` carries the resolved URL **and
ready-to-use credentials**. CHR here is `admin` with an *empty*
password, and inspect hands you the raw Basic `user:password` pair:

```json
"rest-api": { "url": "http://127.0.0.1:8810/rest", "port": 8810,
              "auth": { "username": "admin", "password": "", "basic": "admin:" } }
```

(`basic` is not encoded. `auth.header` carries the ready-to-send
`Basic …` header value if you would rather not encode it yourself.)
Straight to curl:

```sh
url=$(quickchr inspect lab-a --json | jq -r '.services["rest-api"].url')
curl -s -u admin: "$url/system/resource" | jq .
```

That is the same door centrs uses: `--quickchr` loads quickchr's library
and reads the machine's descriptor, the same contract `inspect --json`
prints, never `machine.json`. That is why it needs no credential
configuration from you.[^ground-inspect]

**Published centrs 0.1.10 and `--secure-login`.** centrs 0.1.10 loads its
own nested quickchr 0.5.x, which can't find the login quickchr 0.8+
stores. On a `--secure-login` machine, `centrs … --via rest-api` and
`--via native-api` then fail `quickchr/unsupported-via`, while `--via ssh`
works and `quickchr inspect` is right. Use `--via ssh`, or curl with the
`inspect` credentials, until a centrs release accepts quickchr 0.10; the
**routeros-tikoci-centrs** skill has the details.[^centrs-nested]

## Receive what the guest sends: `--receive`

Guest-to-host UDP (TZSP, syslog, NetFlow) needs no forward: the guest
sends to the gateway `10.0.2.2:<port>` and a host socket bound to
`127.0.0.1:<port>`, **unconnected**, receives it. Since 0.7.0, `--receive`
reserves that port per machine, because SLIRP hides which machine sent a
datagram:

```sh
quickchr start --name lab-a --receive tzsp
# prints: tzsp 10.0.2.2:37008 → 127.0.0.1:37008/udp
quickchr inspect lab-a --json | jq '.receive.tzsp'
```

Known names fill the port (`tzsp` 37008, `netflow` 2055, `ipfix` 4739,
`syslog` 5514). If another machine holds it, the error names the next free
one (`--receive tzsp:37009`); then send the guest to that port.
`quickchr set <name> --receive …` / `--no-receive <name>` change slots on
a running machine. See **routeros-sniffer** for TZSP.[^receive]

## Lab controls: pause, reset, link and one-way faults

Since 0.8.0, a running machine can be faulted without RouterOS config
changes or a QEMU restart. Ports are named `etherN` in NIC order, even
after the guest renames them:[^lab]

```sh
quickchr pause lab-b                    # guest hangs, every NIC keeps carrier
quickchr continue lab-b                 # resumes (about 2 s)
quickchr reset lab-b                    # cold boot in the same QEMU process (~22 s on KVM)
quickchr set lab-a --link ether2=down   # this end loses carrier; the far end keeps it
quickchr set lab-a --link ether2=up
quickchr set lab-a --fault ether2=egress    # drops what lab-a sends; both ends stay running=yes
quickchr list lab-a                         # Fault: ether2 dropping egress (carrier untouched)
quickchr set lab-a --fault ether2=none
```

- **A paused machine refuses guest calls at once**: `exec` fails
  `MACHINE_PAUSED` until `continue`. `list` shows `(paused)`, and
  `shutdown` power-cuts it.
- **`--link` changes one end only.** A socket link has no shared wire, so
  a cable pull is `--link …=down` on both machines; one end down is a
  silent member. RouterOS shows `running=no` within about a second.
- **`--fault` keeps carrier**: `egress`, `ingress` or `both`, like a
  half-failed optic; only protocol timeouts notice.
- **Runtime only.** Neither `--link` nor `--fault` is saved: a new QEMU
  launch (`start`, a device-mode power cycle) brings every NIC up clean.
  Neither combines with other `set` flags.
- **Capture** needs `capture=on|off` on the NIC at creation; `set
  --capture etherN=on|off` then switches it, and `list <m> --json` names
  the pcap (`captures`).
- On macOS/HVF x86, the first pause after a boot of 20 s or more makes the
  guest reboot on `continue` (quickchr#377).

quickchr's `examples/mlag` uses pause, continue, reset, link state and
frame drops against an MLAG pair with LACP-bonded hosts, with optional
capture from boot.

## Device-mode: the window closes at first boot

Two traps, and agents hit them in this order.

**The guest-side route does not work.** `/system/device-mode/update
container=yes` over REST or API does not complete — RouterOS is waiting
for a power cycle it cannot perform on itself — and the feature stays
`false`. Observed live: the call did not return within the 10s client
timeout and `container` was unchanged afterwards. (Whether it would
*ever* return is not established; a field lab reported waiting ~5 min.)
Do not reach for this, and do not read the timeout as a transport
problem.[^dm-trap]

**Provisioning flags apply at a machine's first boot.** quickchr
applies device-mode by provisioning: boot the guest, set the mode,
power-cycle QEMU via the monitor, re-read to confirm (≈45s vs ≈22s
without). That runs on the first boot, so pass it to `add`, or to the
first `start` of a machine `add` created plain. After that boot:[^dm-window]

| `start --device-mode-enable container` on… | 0.5.0+ |
|---|---|
| a machine that never started | applies — "Device-mode verified: mode=rose container=yes" |
| a machine that has booted | refused, `PROVISIONING_WINDOW_CLOSED`, with the `quickchr set …` command to run |
| a machine that already has it | "already applied — nothing to do", and it starts |

(On 0.4.8 an already-booted machine silently ignored the request:
`container=false` stayed false; an already-enabled container stayed enabled.)

**Changing it later.** `quickchr set <name> --device-mode-enable
container` works on a running machine. It prints each setting that will
move, power-cycles once, verifies, and records the change. Read it back
with `quickchr get <name> device-mode`. Observed: 21s, then `container`
listed under Enabled.[^dm-set]

Before 0.5.0 the CLI had no post-boot route: `remove`, then
`add --device-mode-enable …`, then `start` was the only CLI path. The
library's `instance.setDeviceMode()` power-cycles for you on both
versions (see **routeros-tikoci-quickchr**).

The other provisioning flags also refuse after first boot
(`--add-package`, `--add-user`, `--disable-admin`, `--secure-login`,
`--license-*`, `--install-all-packages`). The refusal names the route
that still works: `quickchr set <name> --package <pkg>` (0.5.5+) for a
package, `quickchr set <name> --license --level <level>` for a license,
`quickchr set <name> --secure-login` (0.10.0+) for the managed login.
For anything without one, `quickchr clean <name>`
resets the disk and reopens the window, at first-boot cost. Then repeat
the original command, because a refused request is not saved.[^window]

**centrs over SSH and SFTP needs the managed key.** (quickchr's own
`upload`/`download` can use a password login instead.) `--secure-login`
creates the managed `quickchr` user and installs an SSH key.
`quickchr inspect --json` advertises the key
(`services.ssh.auth.batchModes: ["private-key"]`) only once a batch login
with it has verified; a first boot whose check fails still succeeds, with
a warning, and leaves `batchModes` empty. centrs uses that key
for every SSH path (`execute --via ssh`, `transfer --via sftp`,
`terminal`) and never falls back to a password; without it the call fails
`quickchr/ssh-auth-unavailable`. Pass `--secure-login` at the first boot,
or, since 0.10.0, add it to a running machine:

```sh
quickchr set lab-a --secure-login
# → Managed login ready: SSH key …/machines/lab-a/ssh/id_ed25519 passed a batch login as "quickchr".
```

That took about 15 s on KVM. Running it again only re-checks, and it
leaves the identity alone. It switches the stored login to `quickchr` and
prints where the password went. With `--add-user <u> --secure-login` at
first boot, 0.10.0 creates both users and stores `quickchr` as the login;
before 0.10.0 `--secure-login` was silently ignored next to
`--add-user`. Before connecting, check that `inspect --json` lists
`private-key` in `services.ssh.auth.batchModes` (the key path is
advertised only after quickchr has verified the key).[^secure-login]

**Provisioning renames the guest.** Since 0.7.0 a start that provisions
anything (packages, device-mode, license, users, `--secure-login`, a DHCP
plan, `address=`) sets `/system/identity` to the machine name, so
machines are told apart in WinBox, neighbor lists and the prompt.
`--no-identity` keeps the current one.[^release0710]

Trial licenses take RouterOS's level names `p1`, `p10` and
`p-unlimited` (0.6.0; `unlimited` is accepted for `p-unlimited`, and
failed with HTTP 400 on 0.5.x). `add --license-level` records the level
only, never credentials. The first `start` applies it with explicit
`--license-account`/`--license-password` (or `--license-account-file`/
`--license-password-file`), else both `MIKROTIK_WEB_ACCOUNT` +
`MIKROTIK_WEB_PASSWORD` (or their `_FILE` forms), else the file
`~/.config/quickchr/com.quickchr.mikrotik-web.json`, in that order, and
refuses before booting when none is found. Each source counts only as a
complete pair: an explicit half (one flag) is completed only from the env
vars, else refused (0.8.0). A lone plain env var is ignored in favor of
the saved file, but a lone `_FILE` var is refused (`INVALID_ARGUMENT`), as
is setting both a var and its `_FILE` form. Since 0.9.0 quickchr never touches the OS keychain, and
credentials an older version saved there are not migrated. MANUAL.md
"Moving off the OS keychain" has the steps. In short, `quickchr set <name>
--license --level <level>` on a terminal, against a running machine,
prompts and saves the file, but only with the `MIKROTIK_WEB_*` vars unset
and no saved file in the way; otherwise it uses those silently. It also
**renews that machine's license** at `<level>`, so a free machine gets
the trial. `--add-user <name> --add-user-password-file <path>` keeps a
user password off the command line.[^release0710]

The refusal tells you which side of the line a machine is on — no
detective work needed before relying on a flag:

```sh
quickchr get <name>    # live Device Mode / License / Admin Users
```

Enabling `container` moves the mode itself too (`advanced` → `rose`).
Provisioning needs RouterOS **7.20.8+** *and* a user-mode NIC — with
only socket NICs it fails `NETWORK_UNAVAILABLE`; older 7.x is
boot-only.[^device-mode]

## /app and containers on a CHR

`/app` and `/container` do not work on a fresh CHR. Three things are
missing. One `start` installs the package, enables container
device-mode and attaches a blank disk; you then format the disk and
select it in `/app/settings` before enabling an app:[^app]

```sh
quickchr start --name app-lab --version 7.25.3 --arch x86 \
  --secure-login --device-mode-enable container \
  --add-package container --add-disk 1G
centrs execute --quickchr app-lab --yes '/disk/format pcie1 file-system=ext4'
centrs execute --quickchr app-lab --yes '/app/settings/set disk=pcie1'
```

With published centrs 0.1.10, add `--via ssh` to those two commands:
its REST path can't log in to a `--secure-login` machine on quickchr 0.8+
(see "Driving the router" above).

- **The `container` extra package.** It is not in the base image, and
  it is what provides the `/app` menu. `--add-package container` downloads the
  same version's package, uploads it and reboots. After first boot,
  `quickchr set <name> --package container` (0.5.5+) does the same; no
  manual SFTP.
- **Device-mode `container`.** It is a first-boot provisioning flag like
  any other (see the previous section). It moves the mode to `rose`.
- **A disk for `/app`.** Enabling an app fails until
  `/app/settings disk=` is set, and a CHR has only its boot disk.
  `--add-disk 1G` adds a blank one that RouterOS shows as slot `pcie1`.
  `disk=pcie1` is **rejected until the disk is formatted** ext4. With
  several disks, read the slot from `/disk print` rather than assuming
  `pcie1`. Machines created on 0.8.0 or later put disks and NICs at fixed
  PCI slots, so adding a NIC later no longer renames the disk; on an
  older machine it can, which breaks an `/app/settings disk=` that names
  it.

The `start` took 73 s on HVF (0.6.0, 7.25.1) and 85 s on KVM (0.10.0,
7.25.3): package reboot plus device-mode power-cycle (on 0.10.0 the two
disk commands were checked over REST). After that start, `/app` is
ordinary RouterOS. Two lab-relevant
facts are in **routeros-app-yaml**: an added app starts **disabled**,
and a new app defaults to `use-https=yes`. On the free-license 7.25.1
lab, an app with HTTPS on was still at `wait for reverse proxy` after
150 s and ran once switched to `use-https=no`, so add lab apps with
`use-https=no`. On 7.25.1 `/app/add` takes inline `yaml` and has no
`yaml-url` argument (`PUT /rest/app` with `{"yaml": …}`).

To reach an app's published port from the host, forward it at creation
(`--forward web:9188:8088`); the app's dstnat rule lands on the
`user` NIC's `10.0.2.15`. For the YAML format see
**routeros-app-yaml**. For `/container` networking, images and the
`/app` vs manual choice, see **routeros-container**.

## RouterOS 6: boot-only

quickchr boots RouterOS 6 CHR for v6→v7 migration work (0.5.0+). It is
best-effort, CLI-only, and x86 only. quickchr runs no REST and no
provisioning against it:[^v6]

```sh
quickchr add --name lab6 --version 6.49.23 --arch x86
quickchr start lab6    # ready on a native-API login, ~27s on HVF
centrs retrieve --quickchr lab6 /system/resource --via native-api --no-validate
```

- `--arch arm64` is refused with `INVALID_ARCH`, because MikroTik
  publishes no arm64 CHR for 6.x.
- Every provisioning flag, and the `set` routes, fail with
  `PROVISIONING_VERSION_UNSUPPORTED`.
- `quickchr exec`, `get`'s live groups and REST calls fail at once with
  `REST_UNAVAILABLE` and do not time out. Use the native API, as above.
  `--no-validate` is needed because centrs validates against the 7.x
  command tree.
- `list`, `inspect`, `stop`, `remove` and `start --no-wait` work as on
  7.x. `shutdown` cannot ask a 6.x guest to halt: it waits out its
  timeout and reports a forced power cut, so `stop` is the faster
  equivalent.

On 0.4.8 and earlier, a 6.x `start` waits for a REST API that 6.x does
not have, and times out. Use 7.x there, or upgrade.

## Grounding behind this skill

- [`references/cli-grounding.md`](./references/cli-grounding.md) —
  the live runs (commands, outputs, timings, environment) and an
  explicit list of what was *not* re-verified there.
- quickchr [`MANUAL.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/MANUAL.md),
  [`DESIGN.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/DESIGN.md),
  [`docs/networking.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/docs/networking.md),
  [`CHANGELOG.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/CHANGELOG.md) —
  authoritative behavior reference; the skill favors stable CLI
  concepts over version-specific flags.
- Field lab that motivated this skill: external 3-CHR lab notes
  (muse-app, 2026-09-19/20) — `add`-doesn't-start, detached starts +
  REST polling, cold power-cycle for device-mode, cache-warming gap.

[^split]: Split rationale: tikoci/routeros-skills#21. Library consumers
    stay on **routeros-tikoci-quickchr**; shell-first agents come here.
[^release052]: quickchr [0.5.2 CHANGELOG](https://github.com/tikoci/quickchr/blob/v0.5.2/CHANGELOG.md)
    `[0.5.1]` and `[0.5.2]`;
    [package review](./references/cli-grounding.md#quickchr-052-package-review).
[^release055]: quickchr [CHANGELOG](https://github.com/tikoci/quickchr/blob/v0.6.0/CHANGELOG.md)
    `[0.5.5]` (Bun 1.4.3 minimum, #232; `doctor` proxy and TCG
    reporting, #210) and `[0.5.4]` (offline restart, #233). Not re-run.
[^release060]: quickchr [0.6.0 CHANGELOG](https://github.com/tikoci/quickchr/blob/v0.6.0/CHANGELOG.md)
    `[0.5.3]` through `[0.6.0]` (#256, #261, #268, #276); the
    `INVALID_NETWORK` refusal was reproduced in
    [0.6.0 package review](./references/cli-grounding.md#quickchr-060-package-review).
[^secure-login]: quickchr MANUAL.md `StartOptions` (`secureLogin`,
    #253), CHANGELOG `[0.10.0]` (#280) and tikoci/routeros-skills#56.
    First-boot `--secure-login` reproduced on 0.6.0 with centrs 0.1.9 in
    [0.6.0 package review](./references/cli-grounding.md#quickchr-060-package-review).
    `set --secure-login` on a machine booted without it, the failing and
    then working `centrs --via ssh`, the re-run and the unchanged identity
    are in
    [0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review).
    The `--add-user` + `--secure-login` case is from the CHANGELOG, not
    re-run.
[^release0710]: quickchr [CHANGELOG](https://github.com/tikoci/quickchr/blob/v0.10.0/CHANGELOG.md)
    `[0.7.0]` (identity #265, `--no-network` #287), `[0.8.0]` (NIC
    `speed`/`duplex`/`capture` #335 #338, credential files and half pairs
    #323), `[0.9.0]` (keychain removed #410, iPXE ROM #327, `--json` and
    borderless tables #403 #405) and MANUAL.md §7–§9 and §"Credential
    files". Identity and borderless output were seen in the
    [0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review);
    license credentials, credential files, `--no-network` and the iPXE
    change were not re-run.
[^dhcp-plan]: quickchr CHANGELOG `[0.10.0]` (#258, #448, #408) and MANUAL
    §7 "DHCP clients and the default route", "Static addresses" and
    "Changing a machine's NICs". Run on 0.10.0 / CHR 7.25.3 on
    Linux/KVM: the plan shown by `add` and `list`, the `--no-wait`
    refusal, `set --add-network` before the first boot, the clients at
    distance 100 and 1 in `/ip/dhcp-client`, a ping over two
    `address=` NICs, and the `MACHINE_RUNNING`, booted-machine and
    middle-NIC refusals
    ([0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review)).
    A `socket` NIC with `dhcp=on` stood in for a real LAN; `shared` and
    `bridged` were not used, and the `user`-not-first refusal was not
    re-run.
[^centrs-nested]: tikoci/centrs#687 and tikoci/routeros-skills#86;
    reproduced with published centrs 0.1.10 and quickchr 0.10.0 in
    tikoci/routeros-skills#87. centrs 0.1.10's `package.json` has
    `optionalDependencies: {"@tikoci/quickchr": "^0.5.2"}`, and an
    install next to quickchr 0.10.0 nests quickchr 0.5.6 under it.
[^receive]: quickchr CHANGELOG `[0.7.0]` (#299) and MANUAL §7 "Receive
    slots". The printed slot and the unconnected `127.0.0.1` receiver
    were checked with `start --receive tzsp` on 0.10.0 in
    tikoci/routeros-skills#87 (`routeros-sniffer` footnote
    `slirp-tzsp`); a port clash was not forced.
[^lab]: quickchr CHANGELOG `[0.8.0]` (#375, #334, #369, #338) and MANUAL
    §7 "Link state", "Faults that keep carrier" and "Packet capture".
    `pause`, `continue`, `reset` (same PID), `--link` (carrier lost on one
    end only) and `--fault` (ping lost with both ends `running=yes`) were
    run on 0.10.0 / CHR 7.25.3 on Linux/KVM
    ([0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review)).
    Capture and the HVF pause reboot (#377) were not.
[^app]: tikoci/routeros-skills#37 (first drafted on quickchr 0.4.8 /
    CHR 7.24.5 with a manual SFTP install). The recipe as written here
    was re-run on published quickchr 0.6.0, CHR 7.25.1 x86, HVF, centrs
    0.1.9: package, device-mode, the `pcie1` rejection before formatting,
    the `use-https` stall, a running app with its dstnat rule, and on a
    second machine `set --package container` after first boot and a host
    `curl` through `--forward web:9188:8088`. See
    [/app on CHR](./references/cli-grounding.md#app-on-chr). On 0.10.0
    (CHR 7.25.3, Linux/KVM) the `start` line, `pcie1`, its rejection
    before formatting and `/app/settings disk=pcie1` after were re-run
    over REST; no app was enabled
    ([0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review)).
[^pin]: The 0.7.0 through 0.10.0 changes were checked against quickchr's
    CHANGELOG and source at tag `v0.10.0`, and the published package was
    run on Linux/KVM
    ([0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review)).
    The 0.6.0 changes were checked against the published package
    ([0.6.0 package review](./references/cli-grounding.md#quickchr-060-package-review)).
    The 0.5.2 changes were checked against the published package
    ([package review](./references/cli-grounding.md#quickchr-052-package-review)).
    Pinned observations: the 0.5.0 claims were re-run against
    published `@tikoci/quickchr@0.5.0` and `@tikoci/centrs@0.1.8`,
    CHR 7.24.5 and 6.49.23 x86
    (`references/cli-grounding.md` §quickchr 0.5.0 re-check), and
    checked against quickchr's
    [`CHANGELOG.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/CHANGELOG.md)
    `[0.5.0]` section. Underneath that pass sits the 0.4.8 one (CHR
    7.24.4 x86, QEMU 11.1.1 + HVF on macOS Intel, 0.4.7 as a control):
    the named-socket `dgram` default, the printed transport, the
    three-machine refusal and the POSIX detach all shipped in 0.4.8
    (quickchr #158, #159) and are absent from 0.4.7.
[^ground-add]: `references/cli-grounding.md` §Lifecycle timings.
[^ground-timings]: Same (0.4.8: 22s / 11s); §quickchr 0.5.0 re-check
    (0.5.0: 25s / 20s, CHR 7.24.5). TCG band and the 480s
    `BOOT_TIMEOUT` from the field lab notes.
[^ground-exec]: Same, §Lifecycle timings. `exec --via console` (a normal
    command, an interactive view, a timeout and the exec after it),
    `exec --help`, `remove` and `list --stats` on 0.10.0:
    [0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review);
    every machine was stopped before `remove`. That `remove` stops a
    running machine is read from `removeUnderLock()` and `cmdRemove()` in
    quickchr's source at `v0.10.0`; the orphan refusal (#294) was not
    forced.
[^ground-cache]: `references/cli-grounding.md` §Cache; quickchr
    CHANGELOG 0.4.8 "Added" (`cache add`, `cache key`).
[^field]: Field lab notes: `--add-network` at `add` time, never a
    hand-edited `machine.json`.
[^bg]: 0.4.8: `src/cli/index.ts` — "Background default:
    true. Explicitly foreground only with --fg / --foreground /
    --no-background / --no-bg", and `quickchr start --help` renders
    `--bg / --background   Run in background (default)`. 0.5.0:
    CHANGELOG `[0.5.0]` Breaking, "`start --bg` / `--background` are
    deprecated and do nothing" (tikoci/quickchr#159). The warning text
    is quoted in `references/cli-grounding.md` §quickchr 0.5.0
    re-check.
[^ground-bg]: `references/cli-grounding.md` §Group-kill, which records
    the 0.4.7-vs-0.4.8 before/after. Unchanged in 0.5.0: MANUAL.md
    `start` — "QEMU runs detached in its own session either way".
[^nowait]: quickchr MANUAL.md `start` (`--no-wait` row and the centrs
    0.1.8+ example); CHANGELOG `[0.5.0]` Added (#159). All three
    refusals reproduced in `references/cli-grounding.md` §quickchr
    0.5.0 re-check.
[^shutdown]: quickchr MANUAL.md `stop` ("Power cut: sends SIGTERM to
    QEMU, waits up to 5 seconds, then SIGKILL") and `shutdown`;
    CHANGELOG `[0.5.0]` Added and Fixed (#143). The "guest exited" and
    "already stopped" outcomes were observed on 7.x. The forced
    fallback was observed on RouterOS 6.49.23 with 0.5.2
    (`references/cli-grounding.md` §quickchr 0.5.2 package review); it was not
    forced on 7.x.
[^start-all]: quickchr MANUAL.md `start` (`--all` row); CHANGELOG
    `[0.5.0]`; the `batchFlags` check in `cmdStart()`,
    `src/cli/index.ts` at `v0.5.2` (and at `v0.10.0` for the current
    list, which adds `--no-identity`). The refusal was reproduced in
    `references/cli-grounding.md` §quickchr 0.5.2 package review.
[^socket-path]: Observed on macOS while setting up the 0.5.0 re-check
    (`references/cli-grounding.md`); QEMU reports "Path must be less
    than 104 bytes". The link-creation refusal is quickchr CHANGELOG
    `[0.10.0]` Fixed (#454); not re-run.
[^boot-timeout]: 0.5.0: quickchr MANUAL.md §"Auto-cleanup on boot
    timeout"; CHANGELOG `[0.5.0]` Breaking (#182) and Fixed (#189).
    0.4.8: `cleanupAfterBootFailure()` in `src/lib/quickchr.ts` at tag
    `v0.4.8` calls `stop()`, then `remove()` unless
    `QUICKCHR_PRESERVE_ON_FAILURE=1`. Not forced live in either
    version.
[^dm-set]: quickchr MANUAL.md `set`; reproduced in
    `references/cli-grounding.md` §quickchr 0.5.0 re-check.
[^window]: quickchr MANUAL.md §5 "Provisioning pipeline" (the window,
    the routes table, and `clean()` retaining intent); CHANGELOG
    `[0.5.0]` Fixed (#176). `clean` was not run in the re-check.
[^v6]: quickchr MANUAL.md §"RouterOS 6 (boot-only)"; CHANGELOG
    `[0.5.0]` Added (#182), which also gives the 0.4.8 behavior ("ready
    in ~25 s under HVF instead of timing out against a REST API it does
    not have"). The arm64 refusal, the provisioning
    refusal, the 27s boot, `REST_UNAVAILABLE` and the native-API read
    are in `references/cli-grounding.md` §quickchr 0.5.0 re-check.
[^ground-nic]: `references/cli-grounding.md` §First NIC.
[^ground-l2]: `references/cli-grounding.md` §Named-socket link.
[^ground-forms]: `parseSocketSpecifier()` in quickchr
    `src/lib/network.ts` accepts `socket::<name>`,
    `socket:listen:<port>`, `socket:connect:<port>`,
    `socket:mcast:<group>:<port>`; `docs/networking.md` — "Named
    sockets avoid the listen/connect ordering problem".
[^ground-third]: `references/cli-grounding.md` §Third machine refused.
[^ground-sock]: `references/cli-grounding.md` §Socket create output;
    `defaultSocketMode()` in quickchr `src/lib/socket-registry.ts`.
[^mcast]: quickchr CHANGELOG `[0.9.0]` Breaking (#409, #344); DESIGN.md
    "A named socket says what it is"; tikoci/quickchr#167 (delivery) and
    #169 (permission). The 0.10.0 `create` output ("on loopback", "works
    on Linux only") is quoted in
    [0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review);
    delivery between two mcast members was not re-run. The `listen-connect`
    retry is CHANGELOG `[0.8.0]` Changed (#356), not re-run.
[^ground-drive]: `references/cli-grounding.md` §Driving with centrs
    (`retrieve`, `execute --yes`, and the refusal without `--yes`).
[^ground-tips]: `quickchr exec --help` and bare `quickchr exec` on
    0.4.8, quoted in `references/cli-grounding.md` §Driving with
    centrs; CHANGELOG 0.4.8 "Added" (tips).
[^dm-trap]: `references/cli-grounding.md` §Device-mode — the guest-side
    `/system/device-mode/update container=yes` timing out with
    `container` unchanged, reproduced on 0.4.8 / CHR 7.24.4.
[^dm-window]: 0.4.8: `references/cli-grounding.md` §Device-mode —
    the never-started machine applied and verified the change, the
    already-booted one silently did not. The gate was
    `!existing.lastStartedAt` in `QuickCHR.start()`
    (`src/lib/quickchr.ts`). 0.5.0: tikoci/quickchr#176 shipped. The
    gate is the new `MachineState.provisioning` record, and the refusal
    and the "already applied" path are in §quickchr 0.5.0 re-check.
[^ground-inspect]: `references/cli-grounding.md` §Endpoints and
    credentials (`quickchr inspect --json`, `quickchr get`).
[^ground-poll]: Failure codes from quickchr's `ErrorCode` union
    (`src/lib/types.ts`); the bound-and-diagnose shape is this skill's
    recommendation, verified as a script in
    `references/cli-grounding.md` §Bounded readiness poll.
[^ground-channel]: `quickchr add --help` (`--version`, `--channel`);
    `quickchr --version` prints the resolved stable/long-term versions.
[^ground-concurrent]: [tikoci/quickchr#140](https://github.com/tikoci/quickchr/issues/140)
    (two concurrent starts on 0.4.7 both chose 9140; the second QEMU failed
    its `hostfwd` bind) and the fix,
    [tikoci/quickchr#190](https://github.com/tikoci/quickchr/pull/190),
    released in 0.5.0 (CHANGELOG `[0.5.0]` Fixed, #140 and #181) and
    covered by quickchr's concurrency unit tests and a live two-CHR start.
    See the **routeros-tikoci-quickchr** skill, "Running several CHRs at once".
[^ground-ports]: 0.9.0+: quickchr CHANGELOG `[0.9.0]` Breaking (#407) and
    MANUAL §9; on an empty data dir with 0.10.0 the machines got 8810,
    8820 and 8830
    ([0.10.0 package review](./references/cli-grounding.md#quickchr-0100-package-review)).
    Before 0.9.0: `quickchr add --help` — "`--port-base <port>` Starting
    port number (default: auto-allocated from 9100)"; successive machines
    observed at 9140/9150/9160 in `references/cli-grounding.md`.
[^license]: MikroTik, [CHR: Licensing → CHR License
    Levels](https://manual.mikrotik.com/docs/getting-started/routeros-licensing/chr/chr-licensing#chr-license-levels):
    *"The Free license level allows CHR to run indefinitely with a 1 Mbps
    upload limit per interface. All other RouterOS features are available
    without restrictions."* Paid tiers raise the cap (P1 1 Gbit, P10
    10 Gbit, P-Unlimited), and a 60-day trial of a paid tier is free with
    a MikroTik account. This is MikroTik licensing, not a quickchr
    behavior; `quickchr get <name>` reports `License Level: free` on a
    default machine.
[^device-mode]: quickchr MANUAL.md "Order of operations"
    (`_provisionInstance`); `--device-mode-enable` in
    `src/cli/flags.ts` (accepted by both `add` and `start`, though the
    condensed `add --help` lists only `--device-mode <m>`); the
    user-mode-NIC requirement is the `NETWORK_UNAVAILABLE` guard in
    `QuickCHR.start()`.
