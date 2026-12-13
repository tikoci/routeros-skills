---
name: routeros-tikoci-quickchr
description: "Ground RouterOS config/scripts/API code against a REAL router using quickchr (@tikoci/quickchr) — a CLI + Bun/TS library that downloads, boots, and manages MikroTik CHR VMs on QEMU. Use when: validating generated RouterOS config or scripts against real RouterOS before trusting them; spinning up a disposable CHR for REST/CLI/API iteration; writing integration/lab tests against CHR; needing host↔guest networking for a CHR (port-forward, L2/MNDP capture, guest→host UDP); driving an external RouterOS tool against a live CHR. For raw QEMU/CHR boot mechanics (VirtIO, UEFI vs SeaBIOS, acceleration) without quickchr, use routeros-qemu-chr instead."
---

# Grounding RouterOS with quickchr

Pinned to **0.10.0**. Each release from 0.7.0 to 0.10.0 has a "Breaking"
list in quickchr's `CHANGELOG.md`: read them before upgrading from 0.6.x,
and "Breaking (0.6.0)" before upgrading from 0.5.x. The ones most likely
to bite a library caller: provisioning renames the guest (0.7.0), the first
port block is 8810, not 9100 (0.9.0), the OS keychain is gone (0.9.0),
and a `user` plus `shared`/`bridged` machine makes the LAN its default
route (0.10.0). Where a behavior changed, this skill names the
version.[^versions]

## What this is for

The reliable way to know whether a RouterOS config, script, or API call actually
works is to run it against **real RouterOS** — not to guess from docs. quickchr
([`@tikoci/quickchr`](https://github.com/tikoci/quickchr), npm, MIT, public) makes
that a few lines: it downloads a MikroTik **CHR** (Cloud Hosted Router) image,
boots it under QEMU, provisions it, and hands you a REST/SSH/exec handle. The free
CHR license (1 Mbps, no signup) is enough for config validation, API iteration, and
test grounding.

**Reach for quickchr when** you want to apply config and read it back, iterate on
REST/scripting against a live box, or run integration tests against CHR.

**Don't reach for it** when you only need documentation (use the `rosetta` MCP /
the `routeros-fundamentals` skill), or you're flashing physical hardware (use the
`routeros-netinstall` skill). For raw QEMU boot internals without the quickchr
wrapper, see the `routeros-qemu-chr` skill.

## The grounding loop (core pattern)

```ts
import { QuickCHR } from "@tikoci/quickchr";

const chr = await QuickCHR.start({ name: "lab", channel: "stable" });
// start() resolves REST-READY — provisioning is already done. No second wait needed
// in normal background/library use; waitForBoot() is only a belt-and-suspenders check.

await chr.exec("/ip/firewall/address-list/add list=blocked address=10.9.9.9");
const list = await chr.rest("/ip/firewall/address-list");   // structured read-back
// assert the entry is there → your config is grounded against real RouterOS

await chr.remove();   // tear down
```

`exec()` runs a CLI command (config writes, scripts) and returns `{ output, via }`;
`rest()` does a REST call and returns parsed JSON. Install from npm (`bun add @tikoci/quickchr@0.10.0`)
or run the CLI without installing (`bunx @tikoci/quickchr@0.10.0 <cmd>`). Worked, runnable version:
[`examples/grounding/`](https://github.com/tikoci/quickchr/tree/v0.10.0/examples/grounding).
Minimal boot-and-read smoke test:
[`examples/quickstart/`](https://github.com/tikoci/quickchr/tree/v0.10.0/examples/quickstart).
All examples are runnable `bun run` scripts (`grounding/` is the one `bun:test`); the
full set + coverage map is in
[`examples/COVERAGE.md`](https://github.com/tikoci/quickchr/tree/v0.10.0/examples/COVERAGE.md).

> **Tip — re-run safety.** Give each run a unique machine name and assert on
> values carrying a per-run nonce, so a stale machine from an interrupted run can't
> make a later run pass falsely.

## Key entry points

Pointers, not duplicated signatures — the authoritative, versioned reference is the
quickchr [`MANUAL.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/MANUAL.md) and
the JSDoc in
[`src/lib/types.ts`](https://github.com/tikoci/quickchr/blob/v0.10.0/src/lib/types.ts).
See also [`references/quickchr-api.md`](./references/quickchr-api.md) in this skill.

| Need | Surface |
|---|---|
| Boot / create a machine | `QuickCHR.start(opts)` → REST-ready `ChrInstance` |
| Pick RouterOS | `channel` (`stable`/`long-term`/`testing`/`development`) **or** `version` (`"7.23.1"`); if both, `version` wins (with a warning) |
| Return before ready | `wait: false`, then `instance.waitForBoot()`; refused with provisioning options |
| Architecture | `arch:` — `"x86"` or `"arm64"`; omitted, the physical host's arch (`hostChrArch()` says which) |
| Managed login vs open admin | `secureLogin: true` (managed `quickchr` user, real password, managed SSH key) / `false`. Use `true` for anything that will use SSH/SFTP, centrs over SSH included. A machine booted without it gets the key later with `instance.setSecureLogin()` (0.10.0+; see gotchas) |
| Guest identity | provisioning sets `/system/identity` to the machine name (0.7.0+); `identity: false` keeps it |
| Run a CLI command | `instance.exec(cmd, opts?)` — `opts.via` is `auto`/`rest`/`console`/`qga`. The type also lists `ssh`, but `exec()` still throws `EXEC_FAILED` for it on 0.10.0; for SSH use `centrs execute --quickchr <name> --via ssh` |
| REST call | `instance.rest(path, init?)` |
| Move files | `instance.upload(local, remote?)` / `instance.download(remote, local)` |
| Add a package | `packages` at first boot, or `instance.installPackage(name)` later (downloads + reboots; returns installed names) |
| Pre-download an image | `cacheAdd({ channel \| version, arch })` — no machine |
| Size your own timeouts | `defaultBootTimeout(arch, withPackages?, accel?)` — the per-attempt budget `start()` uses |
| Custom port-forwards | `extraPorts` / CLI `--forward` (see Networking) |
| Receive what the guest sends | `receivePorts` / CLI `--receive`; `addReceivePort()` etc. on a running machine (0.7.0+) |
| Extra NICs | `networks` / CLI `--add-network`, string or `NetworkInput` object with `speed`, `duplex`, `capture`, `dhcp`, `routeDistance`, `defaultRoute`, `address` (see Networking) |
| Change a stopped machine's NICs | `instance.changeNetworks()` / `addNetwork()` / `removeNetwork()` (0.10.0+) |
| Lab faults on a running machine | `pause()` / `continue()` / `reset()`, `link()`, `fault()` / `faults()`, `capture()` / `captureFiles()` (0.8.0+; see Lab controls) |
| Named L2 links you own | `createNamedSocket()` / `getNamedSocket()` / `listNamedSockets()` / `removeNamedSocket()` (0.8.0+) |
| Connection surface for a child process | `instance.subprocessEnv()` / `instance.descriptor()` |
| Snapshots | `instance.snapshot(...)` |
| Change device-mode after boot | `instance.setDeviceMode(opts)` (power-cycles the VM) |
| Tear down | `instance.stop()` (power cut) / `instance.shutdown()` (guest shutdown first) / `instance.remove()` / `instance.destroy()` |

Shell-first agents (terminal, forum answers): the **routeros-tikoci-quickchr-cli**
skill owns the CLI lifecycle (`add`, `start`, `networks`, `cache`)
and the `centrs --quickchr` driving pattern — this skill does not repeat
it. Library dependency patterns (npm / `file:` / `bun link`):
[`examples/README.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/examples/README.md).
CLI without installing: `bunx @tikoci/quickchr@0.10.0 <cmd>`.

## Networking — which mechanism for which traffic

The default `user` (SLIRP) NIC handles management (REST/SSH/WinBox via host-port
forward) and is all most grounding needs. Reach past it only for these shapes
(full by-goal guide:
[`docs/networking-recipes.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/docs/networking-recipes.md)):

| You want… | Direction | Mechanism |
|---|---|---|
| Reach a guest TCP/UDP service (REST, SSH, WinBox, SNMP, container port) | host → guest | `user` NIC + `hostfwd` (`--forward` / `extraPorts`) |
| Reach a guest service on many/dynamic ports (e.g. btest data ports) | host → guest | `hostfwd` **range** (`--forward name:9200-9210:2000-2010/udp`) |
| Receive UDP the **guest sends** (syslog, NetFlow, TZSP, a server replying) | guest → host | guest sends to gateway `10.0.2.2:<port>`; host binds an **unconnected** socket — **no forward**. `receivePorts` / `--receive` reserves the port per machine (0.7.0+) |
| Receive guest **L2 frames / broadcasts** (MNDP, MAC-Telnet, raw Ethernet) | guest ↔ host | `socket-connect` L2 NIC (host runs a TCP server) |
| L2 link between two VMs | VM ↔ VM | `socket::<name>` named socket (default `dgram` unix pair, where **either machine may start first**; `listen-connect` on Windows, either order on QEMU 8.0+ and listener first on older or unreadable QEMU; `--mode mcast` is UDP multicast, Linux only — see gotchas) or an explicit `socket:listen:`/`socket:connect:` pair (listener starts first; it binds `127.0.0.1` since 0.8.0) |
| Real LAN presence / DHCP from the host | full L3 | `shared` or `bridged:<iface>` (macOS without root: `quickchr networks create <net>` once per network, a sudo step, QEMU 7.2+). Since 0.10.0 it gets a DHCP client and the default route at first boot |

Two non-obvious points worth keeping:

- **guest → host UDP needs no forward.** The gateway `10.0.2.2` *is* the host from
  inside the VM. A datagram the guest sends to `10.0.2.2:<port>` reaches a host
  socket bound on loopback — but **leave that host socket unconnected** (`recvfrom`):
  SLIRP relays it from a rewritten source (`127.0.0.1:<ephemeral>`), so a
  `connect()`-ed socket filters it out. `instance.hostGatewayIp` (`10.0.2.2`) and
  `instance.captureInterface` (`lo0`/`any`) expose the constants. Runnable:
  [`examples/udp-gateway/`](https://github.com/tikoci/quickchr/tree/v0.10.0/examples/udp-gateway).
- **`user` terminates Layer 2.** For MNDP/MAC-Telnet/broadcasts, add a
  `socket-connect` NIC — the host runs a TCP server, QEMU streams length-prefixed
  guest frames to it (rootless, loopback-only, cross-platform). Recipe + wire
  detail: [`docs/mndp.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/docs/mndp.md);
  [`examples/mndp/`](https://github.com/tikoci/quickchr/tree/v0.10.0/examples/mndp).
  Keep `user` **first** (ether1) in any multi-NIC config. quickchr reaches
  the guest through it: readiness, provisioning and every forward use the
  guest's `10.0.2.15`. Since 0.10.0 a first boot that waits (also the
  first boot after `clean()`) refuses a `user` NIC listed later; a booted
  machine is not checked. `networks` *replaces* the default
  NIC, so list `"user"` yourself: since 0.6.0 a waiting, non-provisioning
  `start()` with no `user` NIC is refused with `INVALID_NETWORK` before
  anything downloads (`wait: false` boots it without waiting).
  Provisioning needs a `user` NIC regardless and fails with
  `NETWORK_UNAVAILABLE` without one. `networks: []` means no NIC at all
  (0.7.0+), not the default one.[^nic]

**First-boot NIC setup (0.10.0).** On a new machine with `user` first,
quickchr configures more NICs at first boot, over REST. It needs RouterOS
7.20.8+: an older guest skips the automatic clients with a warning, and
refuses an explicit client option or `address` with
`PROVISIONING_VERSION_UNSUPPORTED`.

- **A DHCP client on each real NIC** (`shared`, `bridged`, `vmnet-*`), at
  route distance 1, 2, … in NIC order, and `ether1`'s client moves to
  distance 100. The LAN becomes the default route once its lease binds;
  until then `ether1` at 100 carries traffic. `dhcp: false`
  (`,dhcp=off`) removes only that NIC's client, so keeping 0.9's
  user-only routing takes it on **every** real NIC; `dhcp: true` gives a `socket` or
  `tap` NIC a client too; `routeDistance` and `defaultRoute` set the rest.
  `start()` polls about 10 s for the lease and does not fail without one.
- **`address: "10.58.0.1/24"`** adds a static `/ip/address` and its connected subnet (no default route
  or gateway), and
  turns that NIC's DHCP client off. It is refused on `user` and inside
  `10.0.2.0/24`.

Either makes the first boot a provisioning run, so it also sets the
identity, and `wait: false` or `frozen` is refused on it. The plan is fixed
when the machine is created (`dhcp: false` is a creation-time choice) and
is applied again after `clean()`; `instance.changeNetworks()` on a machine that
has never booted plans a new NIC the same way. On a booted machine it
refuses these options and names the RouterOS commands instead. `/app`
ports forwarded through `user` have not been checked on a machine whose
LAN is the default route (quickchr#436).[^dhcp-plan]

## Lab controls (0.8.0+)

For fault tests on a running machine, without RouterOS config changes or a
QEMU restart. `examples/mlag` uses pause, continue, reset, link state and frame drops,
with optional capture from boot.

| Call | Effect |
|---|---|
| `pause()` / `continue()` | QEMU `stop`/`cont`: the guest hangs with every NIC's carrier up, like a hung switch. `rest()`, `exec()` and `qga()` fail at once with `MACHINE_PAUSED` until `continue()` |
| `reset()` | `system_reset`: RouterOS cold-boots in the same QEMU process, sockets kept; resolves REST-ready |
| `link("ether2", "down")` | drops carrier on **this machine's** NIC only (`set_link`); the far end of a socket link keeps carrier, so a cable pull is a call on both machines |
| `fault("ether2", { drop: "egress" })` | drops every frame one way (or `both`) while both ends stay `running=yes`, like a half-failed optic. `null` clears; `faults()` reads them back |
| `capture()` / `captureFiles()` | per-NIC pcap through QEMU `filter-dump`, one file per QEMU start. The NIC needs `capture` set at creation: `true` or `{ start: "on" }` to record from boot, `{ start: "off" }` to start paused (`dir` sets the directory). `capture(port, "on" \| "off")` only switches that filter, and is refused on a NIC without one |

Ports are named `etherN` in NIC order, even after the guest renames them.
`link()` and `fault()` are runtime only: a new QEMU launch brings every NIC
up with no fault. On macOS/HVF x86, the first pause after a boot of 20 s or
more makes the guest reboot on `continue()` (quickchr#377). LACP bond
members need `speed` and `duplex` on the NIC, or RouterOS gives them LACP
key 0.[^lab]

## Driving an external tool against a live CHR

To point a separate process at a running CHR (a schema extractor, a protocol
suite, a CLI), use the stable connection surface instead of reading `machine.json`:

```ts
const env = await chr.subprocessEnv();   // URLBASE, BASICAUTH, QUICKCHR_*
Bun.spawn(["my-tool"], { env: { ...process.env, ...env } });
```

`BASICAUTH` / `QUICKCHR_AUTH` are the **raw `user:password`** string (not a
header) — base64-encode for HTTP Basic: `Authorization: Basic ${btoa(env.BASICAUTH)}`.
`URLBASE` already includes the `/rest` base. `descriptor()` gives the same surface
as a structured record: `services` (`rest-api`, `native-api`, `ssh`, each
with `url`/`port` and its own `auth`; for REST, `auth.basic` is the raw
pair and `auth.header` the encoded header), `customForwards`, `status` and
`version`. **Both are
secret-bearing** — pass via env, don't log. Always check a machine is `running`
before using stored ports. Runnable:
[`examples/harness/`](https://github.com/tikoci/quickchr/tree/v0.10.0/examples/harness).

## Running several CHRs at once

Concurrent creations are safe (quickchr#190):[^ground-lock]
auto-allocated machines get distinct port blocks and NIC MACs whether
they come from one process or several. An explicit `portBase` is never
moved: one that overlaps another machine's block is refused with
`PORT_CONFLICT`. Lifecycle calls on *one* machine are ordered by a
per-machine lock. `stop()`, `clean()` and `remove()` wait (up to the
boot timeout) for an operation already in progress. The exception is a
machine started in the foreground: it holds the lock until its VM
exits, so they fail at once instead. A second `start()` of the same
machine also fails at once. Both failures are `MACHINE_LOCKED`, and
the message names the operation, pid and age of the holder.

On 0.4.7, concurrent *creations* collided: two
`QuickCHR.start()` calls in one `Promise.all`, or two `quickchr start`
processes, could both pick the same auto-allocated port block, and one
QEMU then failed with `SPAWN_FAILED` (*"Could not set up host
forwarding rule"*).[^ground-race] For versions before the 0.5.0 fix, create machines
one at a time, or give each an explicit `portBase` at least 10 apart.
Once created, machines can run side by side.

## Using quickchr in another project's tests

The pattern for a project that boots CHRs from its own `bun:test`
integration tests. quickchr's MANUAL has the full example and the timeout
arithmetic:
[Using quickchr in another project's tests](https://github.com/tikoci/quickchr/blob/v0.10.0/MANUAL.md#using-quickchr-in-another-projects-tests).
centrs's own integration tests work this way.[^tests]

- **Download first, outside every test timeout.** Call `cacheAdd()` in a
  bunfig preload, or run `quickchr cache add` as a CI step. Then boot the
  `version` it returns, not the channel, so a channel that moves between
  the two steps cannot start a download inside a test.
- **Create and boot with one `start()`** on a random name
  (`myapp-it-<hex>`). Don't use `add()` then `start({ name })`: `start()`
  claims a new name under the same locks and returns the handle. On a
  first-boot timeout quickchr normally stops and removes the machine it
  just made; if that cleanup fails, or `QUICKCHR_PRESERVE_ON_FAILURE=1`
  is set, the printed name and the failure report find what was kept.
  (On 0.6.0 and earlier, `start()` on a machine `add()` made also ignored
  `timeoutExtra`; fixed in 0.7.0, quickchr#291.)
- **Keep stdout the test's own.** Send `onProgress` to stderr, pass it
  to `start()`, and pass `logger: createLogger(onProgress)` to
  `cacheAdd()`. In the warm-cache background recipe that left no quickchr
  output on stdout. (On 0.6.0 and earlier, `add()` printed its image line
  to stdout anyway; fixed in 0.7.0, quickchr#290.)
- **The hook timeout must outlive quickchr's own waits**, so a slow boot
  ends in quickchr's `BOOT_TIMEOUT` report instead of the runner cutting it
  off. For a start **without provisioning** (the MANUAL's recipe), start
  from `defaultBootTimeout(arch, false, "tcg")` and add the margins the
  MANUAL lists (`timeoutExtra` twice, for the respawn, plus 300 s for the
  lock, the failure report and the stop). Provisioning adds waits on top:
  the package-install reboot waits up to `defaultBootTimeout(arch, true,
  accel)` and the device-mode power-cycle up to `defaultBootTimeout(arch,
  false, accel)` for the boot and again for the device-mode API, so add
  those, or keep provisioning out of the test's `start()`.[^tests]
- **Print the machine name** (to stderr) before `start()`, so a killed run
  says what it left behind, and **`remove()` in `afterAll`**.
- **In CI, give the run its own `QUICKCHR_DATA_DIR`** (an absolute path in
  the runner's temp directory; a relative one is refused since 0.6.0) and
  cache `<data dir>/cache` between runs. Read ports from the instance,
  never a fixed number: the first machine got 9100 before 0.9.0 and gets
  8810 now.
- **Pass `arch` when the test depends on it.** Omitted, it is the physical
  host's arch since 0.7.0, also for an x64 Bun under Rosetta on Apple
  Silicon (before 0.7.0 that picked x86, quickchr#293). `hostChrArch()`
  returns the default.

## Grounding gotchas & known limitations

- **Provisioning floor:** managed login, package install, and `exec`-write
  provisioning need RouterOS **7.20.8+**; older 7.x is boot-only. quickchr
  also boots RouterOS 6 (x86, CLI only, no REST, no provisioning): see
  **routeros-tikoci-quickchr-cli**.
- **Provisioning runs once, at first boot.** Provisioning
  options passed to `start()` on a machine that has booted throw
  `PROVISIONING_WINDOW_CLOSED`, which
  names the route that still works (`setDeviceMode()`,
  `installPackage()`, or `clean()` and start again). (On 0.4.8 they
  were silently dropped.)[^window]
- **The managed SSH key.** centrs needs the batch-verified key that
  `descriptor()` advertises for every SSH/SFTP path (quickchr's own
  `upload()`/`download()` can fall back to the password). A machine gets it
  from `secureLogin: true` at first boot, or, since 0.10.0, from
  `instance.setSecureLogin()` on a running machine, which adds the
  `quickchr` user and key without recreating anything (and is safe to run
  again). With `user` at first boot, 0.10.0 creates both users and stores
  `quickchr` as the login; before 0.10.0 `secureLogin` was silently
  ignored next to `user`. Before connecting, check that `descriptor()`
  lists `private-key` in `services.ssh.auth.batchModes`, which quickchr
  does only after verifying the key.[^secure-login]
- **Published centrs 0.1.10 and a managed login.** centrs 0.1.10 uses its
  own nested quickchr 0.5.x, which cannot find the login quickchr 0.8+
  stores, so on a `secureLogin` machine its REST and native API fail
  `quickchr/unsupported-via` while SSH works. See the
  **routeros-tikoci-centrs** skill for the workaround until a centrs
  release accepts quickchr 0.10.
- **Provisioning renames the guest.** Since 0.7.0 any provisioning run
  (packages, device-mode, license, users, `secureLogin`, the 0.10.0 DHCP
  plan or `address`) also sets `/system/identity` to the machine name.
  Pass `identity: false` to keep it. A boot-only start and
  `setSecureLogin()` leave the identity alone.
- **A machine whose QEMU another user owns** (one started with `sudo`) is
  refused by `stop()`, `shutdown()`, `remove()` and `clean()` with
  `PERMISSION_DENIED` since 0.6.0. Run them as that user against the same
  data dir.
- **`remove()` does not protect a running machine.** On a machine with
  readable state it stops a running QEMU, then deletes the machine and its
  disks. Only `QuickCHR.removeOrphan()`, for a directory with no readable
  `machine.json`, refuses with `MACHINE_RUNNING` while that directory's
  QEMU is alive (0.7.0, #294), and then deletes nothing.
- **Teardown can fail now.** `stop()`, `remove()`, `clean()` and
  `shutdown()` throw `PROCESS_FAILED` when QEMU survives SIGKILL (0.9.0),
  where they used to report success. An `afterAll` that must not throw
  should catch and log it.
- **`BOOT_TIMEOUT` on a restart:** 0.5.0 preserves a machine that
  booted before. A machine created by
  the same call is still removed, and one `add()` created that never
  booted is reset. On 0.4.8 the machine was removed instead, so set
  `QUICKCHR_PRESERVE_ON_FAILURE=1` there before restarting one you
  configured.[^boot-timeout]
- **QGA (`--via=qga`) needs KVM** — RouterOS only starts the guest agent under a
  KVM hypervisor, so it's unavailable under HVF (macOS) and TCG. Use REST/exec.
- **`socket-mcast` works on Linux only.** Since 0.9.0 quickchr passes
  `localaddr=127.0.0.1`, so the group is joined and sent on loopback, not
  the LAN NIC, and a Linux host firewall no longer drops it. A host-side
  listener must join on `127.0.0.1` too. It still fails silently in
  seccomp-filtered sandboxes (the `sendto()` is refused while the join
  succeeds). On macOS it carries no frames at all (QEMU's socket can't
  send there; quickchr warns), and on Windows it is refused with
  `INVALID_NETWORK`. Prefer `dgram` (the default) or
  `socket:listen:`/`socket:connect:` for two machines; use `mcast` only
  for N-way. Shell-first agents: see the **routeros-tikoci-quickchr-cli**
  skill for the CLI lifecycle.
- **Cross-arch TCG x86-on-arm64 is not viable** (x86 I/O emulation is too slow);
  aarch64-on-x86 is fine. KVM/HVF require host/guest arch match.
- **Free CHR is rate-limited to 1 Mbps** — fine for config/API grounding, not
  throughput tests. A free 60-day trial removes the limit.

> **Flakes:** these examples and recipes are grounded on real CHR runs. If you hit
> a *non-deterministic* failure (a boot that wedges, an intermittent REST error),
> re-run once; if it persists, please file an issue with `qemu.log` at
> <https://github.com/tikoci/quickchr/issues> rather than working around it
> silently.

## Authoritative docs & related skills

- quickchr repo: [README](https://github.com/tikoci/quickchr/blob/v0.10.0/README.md) ·
  [MANUAL](https://github.com/tikoci/quickchr/blob/v0.10.0/MANUAL.md) ·
  [DESIGN](https://github.com/tikoci/quickchr/blob/v0.10.0/DESIGN.md) ·
  [docs/](https://github.com/tikoci/quickchr/tree/v0.10.0/docs) ·
  [examples/](https://github.com/tikoci/quickchr/tree/v0.10.0/examples)
- [`references/quickchr-api.md`](./references/quickchr-api.md) — fuller API map
  (start options, `ChrInstance` methods/properties, port layout, error codes).
- **routeros-qemu-chr** — raw QEMU/CHR boot internals (VirtIO, UEFI/SeaBIOS,
  acceleration) underneath quickchr.
- **routeros-fundamentals** — RouterOS CLI/REST/scripting once the CHR is up.
- **routeros-sniffer** / **routeros-mndp** — TZSP capture and MNDP wire format
  (the gateway-UDP and `socket-connect` recipes above feed these).

[^versions]: quickchr
    [`CHANGELOG.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/CHANGELOG.md)
    `[0.5.0]` through `[0.10.0]`;
    [0.10.0 package review](../routeros-tikoci-quickchr-cli/references/cli-grounding.md#quickchr-0100-package-review),
    [0.6.0 package review](../routeros-tikoci-quickchr-cli/references/cli-grounding.md#quickchr-060-package-review)
    and, before it, the
    [0.5.2 package review](../routeros-tikoci-quickchr-cli/references/cli-grounding.md#quickchr-052-package-review). The 0.5.0 behavior here was re-run against the published
    package (`routeros-tikoci-quickchr-cli/references/cli-grounding.md`
    §quickchr 0.5.0 re-check).
[^window]: quickchr MANUAL.md §5 "Provisioning pipeline"; CHANGELOG
    `[0.5.0]` Fixed (#176). 0.4.8's silent drop is reproduced in
    `routeros-tikoci-quickchr-cli/references/cli-grounding.md` §Device-mode.
[^boot-timeout]: 0.5.0: quickchr MANUAL.md §"Auto-cleanup on boot
    timeout" and CHANGELOG `[0.5.0]` (#182, #189). 0.4.8:
    `cleanupAfterBootFailure()` in `src/lib/quickchr.ts` at tag
    `v0.4.8` stops QEMU, then removes the machine unless
    `QUICKCHR_PRESERVE_ON_FAILURE=1`.
[^ground-race]: [tikoci/quickchr#140](https://github.com/tikoci/quickchr/issues/140):
    two concurrent `QuickCHR.start()` calls on quickchr 0.4.7 both chose
    `portBase=9140`, and the second QEMU failed `hostfwd=tcp::9145-:8291`
    with `SPAWN_FAILED`. The issue records a second collision at 9100 and
    the cause: the port block is chosen before any lock is taken.
[^ground-lock]: [tikoci/quickchr#190](https://github.com/tikoci/quickchr/pull/190),
    which closes #140, #180 and #181, released in 0.5.0. quickchr's
    [`MANUAL.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/MANUAL.md#static-methods-on-quickchr)
    (**Concurrency**) states the guarantee. It is covered by quickchr's
    `test/unit/machine-lock-concurrency.test.ts` (one `Promise.all` of
    four creations, and three processes started at the same instant, get
    distinct blocks) and by a live test in which two concurrent starts
    both boot (`test/integration/start-stop.test.ts`, "concurrent starts").
[^nic]: quickchr CHANGELOG `[0.6.0]` Breaking and Fixed (#268); the
    refusal was reproduced against the published 0.6.0 package in
    `routeros-tikoci-quickchr-cli/references/cli-grounding.md`
    §quickchr 0.6.0 package review. `networks: []` is CHANGELOG `[0.7.0]`
    (#287), and the `user`-not-first refusal is `[0.10.0]` (#258); neither
    was re-run.
[^dhcp-plan]: quickchr CHANGELOG `[0.10.0]` (#258, #448, #408) and MANUAL
    §7 "DHCP clients and the default route", "Static addresses" and
    "Changing a machine's NICs". Run through the CLI on the published
    0.10.0 package with a `socket` NIC given `dhcp=on` in place of a real
    LAN, `address=` and `set --add-network` before and after a first boot
    ([0.10.0 package review](../routeros-tikoci-quickchr-cli/references/cli-grounding.md#quickchr-0100-package-review)).
    A `shared`/`bridged` NIC was not used.
[^lab]: quickchr CHANGELOG `[0.8.0]` (#375, #334, #369, #338, #335) and
    MANUAL §7 "Link state", "Faults that keep carrier" and "Packet
    capture". `pause`/`continue`/`reset`, `--link` and `--fault` were run
    through the CLI on 0.10.0
    ([0.10.0 package review](../routeros-tikoci-quickchr-cli/references/cli-grounding.md#quickchr-0100-package-review));
    the library calls and capture were not.
[^tests]: quickchr MANUAL.md §4 "Using quickchr in another project's
    tests" (tikoci/quickchr#296, merged in #297). The MANUAL's example ran
    as a `bun:test` against the published 0.6.0 package: one pass in 22 s,
    nothing from quickchr on stdout, the machine removed afterwards
    (`routeros-tikoci-quickchr-cli/references/cli-grounding.md`
    §quickchr 0.6.0 package review). The provisioning waits are read from
    [`src/lib/quickchr.ts` at v0.6.0](https://github.com/tikoci/quickchr/blob/v0.6.0/src/lib/quickchr.ts):
    the package-install reboot wait and the device-mode power-cycle's
    `waitForBoot` and `waitForDeviceModeApi`, each with its own
    `defaultBootTimeout`. Not forced live.
[^secure-login]: quickchr MANUAL.md `StartOptions` (`secureLogin` row,
    #253) and CHANGELOG `[0.10.0]` (#280). On 0.6.0 a `--secure-login`
    machine's `inspect --json` listed `batchModes: ["private-key"]`, and
    `centrs execute --via ssh` reached it. On 0.10.0, `quickchr set
    <name> --secure-login` (the CLI form of `setSecureLogin()`) gave a
    machine booted without it the same result in about 15 s, and a second
    run only re-checked
    ([0.10.0 package review](../routeros-tikoci-quickchr-cli/references/cli-grounding.md#quickchr-0100-package-review)).
    The `user` + `secureLogin` case is from the CHANGELOG, not re-run.
