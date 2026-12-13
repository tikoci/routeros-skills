# quickchr API reference (for automation)

## Contents

- Trigger terms
- `QuickCHR.start(opts)` → `ChrInstance`
- `ChrInstance`
  - `exec` details (what you otherwise need `types.ts` for)
  - Connection surface for child processes
- Helpers for callers that boot CHRs (tests, CI)
- Port layout
- Error codes
- CLI ↔ library parity

A fuller map of the `@tikoci/quickchr` library surface than the SKILL body. This is
a navigational summary — the **authoritative, versioned** source is the quickchr
[`MANUAL.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/MANUAL.md) and the JSDoc
in [`src/lib/types.ts`](https://github.com/tikoci/quickchr/blob/v0.10.0/src/lib/types.ts).
Verify signatures there before relying on exact shapes; this doc favors stable
concepts over version-specific detail. Installed from npm as `@tikoci/quickchr`
(`bun add @tikoci/quickchr@0.10.0`, or `bunx @tikoci/quickchr@0.10.0 <cmd>` without installing).

Pinned to **0.10.0**. Rows that changed after 0.6.0
are labelled where the difference matters. The surface follows the
`[0.5.3]` through `[0.10.0]` sections of quickchr's
[`CHANGELOG.md`](https://github.com/tikoci/quickchr/blob/v0.10.0/CHANGELOG.md) and
was checked against `src/lib/types.ts`, `src/lib/quickchr.ts` and
`src/index.ts` at tag `v0.10.0`, the commit the published package names
([package review](../../routeros-tikoci-quickchr-cli/references/cli-grounding.md#quickchr-0100-package-review)).

## Trigger terms

quickchr, `@tikoci/quickchr`, CHR, Cloud Hosted Router, ground/validate RouterOS
config against a real router, disposable RouterOS VM, CHR integration test, QEMU
RouterOS, `QuickCHR.start`, `ChrInstance`, `exec`/`rest` against CHR, host↔guest
port-forward, guest→host UDP, MNDP/L2 capture from CHR.

## `QuickCHR.start(opts)` → `ChrInstance`

Returns a **REST-ready** instance for RouterOS 7: download, boot, and
provisioning have completed when the promise resolves (background/library
use). RouterOS 6 uses native-API login readiness and has no REST or
provisioning. `wait: false` returns before either readiness check.
Common `StartOptions`:

| Field | Meaning / default |
|---|---|
| `name` | machine name (must not start with `-`); auto-generated from version+arch if omitted |
| `channel` | one of `"stable"`, `"long-term"`, `"testing"`, `"development"` (default `stable`) |
| `version` | pinned RouterOS, e.g. `"7.23.1"`. If `channel` is also given, `version` wins and `channel` is ignored with a warning (#178). A channel name passed as `version` is accepted with a warning. RouterOS 6 is accepted (`"6.49.23"`, x86 only, boot-only: no provisioning, no REST). |
| `arch` | `"x86"` or `"arm64"` or `"auto"` (default: the physical host's arch, `hostChrArch()`; `"auto"` is an explicit synonym). Since 0.7.0 an x64 Bun under Rosetta on Apple Silicon gets `arm64`; it used to get `x86` (#293) |
| `cpu` | vCPUs (default `1`) |
| `mem` | MiB RAM (default `512`; `1024` for cross-arch TCG) |
| `background` | `true` (default) — QEMU's stdio goes to a log file, **and since 0.4.8 it is spawned into its own session on POSIX** (`detached: true`), so a signal to the caller's process group no longer reaches it; Windows uses a detached child for the same reason. `false` = foreground, serial on stdio — **except when provisioning options are also set**: `start()` then boots detached anyway (`spawnInBackground = background \|\| (!background && hasProvisioning)`), provisions, `stop()`s, and relaunches with serial attached, so a foreground provisioning run is really boot → provision → full restart. Note none of this is "return immediately": with default `wait`, `start()` resolves after the version-specific readiness check. |
| `wait` | `true` (default). `false` resolves once QEMU is running, with state and ports saved, and leaves readiness to you (`instance.waitForBoot()`). Throws `INVALID_ARGUMENT` with any provisioning option, including ones `add()` recorded for a first boot, or with `background: false`. (#159) |
| `secureLogin` | `true` → managed `quickchr` user with a stored password **and a managed SSH key** that `descriptor()` advertises (`services.ssh.auth.privateKeyPath`); `false`/omitted → open admin. **Pass `true` whenever centrs will reach the machine over SSH or SFTP** (quickchr's own `upload()`/`download()` can use the password instead). `descriptor()` lists `private-key` in `services.ssh.auth.batchModes` only after quickchr verifies the key, so check that before connecting. A booted machine gets the key with `instance.setSecureLogin()` (0.10.0+, #280; before that, only `clean()` and a new first boot did). With `user`, 0.10.0 creates both users and stores `quickchr` as the login; before 0.10.0 `secureLogin` was ignored next to `user`, without a warning. `user: { name: "quickchr" }` with it is refused. Since 0.5.5, `upload()`/`download()`/`installPackage()` offer that key (#229). Inverse alias: `noAuth` (`noAuth: true` ≙ `secureLogin: false`; `secureLogin` wins if both set). Prefer `secureLogin`. **Must be explicitly `true` to take effect** — provisioning tests `secureLogin === true`, so omitting it leaves `admin` password-less (observed: `inspect --json` reports `"password": ""`). That open-admin result holds only when nothing else changes admin's state: `disableAdmin: true` is applied independently and will disable `admin` even with no managed account, warning *"disabling admin without creating another user — you may lose access"*; an explicit `user` creates that user but does not disable `admin`. (Doc comments in 0.4.8 said `secureLogin` defaults to true; the code never did — the comments were fixed in 0.5.0, tikoci/quickchr#178.) |
| `user` | `{ name, password }` custom user (provisioning, ≥ 7.20.8) |
| `disableAdmin` | disable default admin after boot (provisioning, ≥ 7.20.8) |
| `packages` | `string[]` extra packages to install (provisioning, ≥ 7.20.8) |
| `installAllPackages` | install all packages from all_packages.zip (overrides `packages`) |
| `license` | one-shot trial license at first start: `"p1"` / `"p10"` / `"p-unlimited"` or `LicenseOptions`. 0.6.0 sends RouterOS's spelling `p-unlimited` and still accepts `"unlimited"` for it; on 0.5.x `"unlimited"` failed with HTTP 400. Credentials come from `LicenseOptions`, else both `MIKROTIK_WEB_ACCOUNT` + `MIKROTIK_WEB_PASSWORD` (or their `_FILE` forms), else `~/.config/quickchr/com.quickchr.mikrotik-web.json` (0.9.0+). The OS keychain is no longer read or migrated (#410). Each source counts only as a complete pair: half a pair in `LicenseOptions` throws `INVALID_ARGUMENT` unless the env vars supply the other half (0.8.0, #323). A lone plain env var is ignored in favor of the saved file; a lone `_FILE` var, or a var set together with its `_FILE` form, throws `INVALID_ARGUMENT` |
| `deviceMode` | `/system/device-mode` config (provisioning, ≥ 7.20.8) |
| `identity` | `false` keeps the guest's `/system/identity`. By default a provisioning start sets it to the machine name (0.7.0+, #265); `clean()` replays the choice |
| `networks` | `NetworkInput[]` — replaces the default single `user` NIC (see networking). Each entry is a string (`"user"`, `"socket::lab"`) or an object with `type` plus optional `speed`, `duplex`, `capture` (0.8.0), `dhcp`, `routeDistance`, `defaultRoute` and `address` (0.10.0), all fixed at creation. `[]` means no NIC at all (0.7.0+, #287). Since 0.6.0 a waiting, non-provisioning `start()` with no `user` NIC is refused with `INVALID_NETWORK` before anything downloads: list `"user"` first, or pass `wait: false` to boot without waiting. Provisioning needs a `user` NIC regardless (`NETWORK_UNAVAILABLE`) (#268). Since 0.10.0 a waiting first boot (also after `clean()`) refuses a `user` NIC not listed first, and a new machine with `user` plus `shared`/`bridged`/`vmnet-*` gets a DHCP client on each at first boot that makes the LAN the default route (`dhcp: false` opts out one NIC; user-only routing needs it on every real NIC, #258). The plan and `address` need RouterOS 7.20.8+: older guests skip the automatic clients with a warning and refuse explicit client options or `address` with `PROVISIONING_VERSION_UNSUPPORTED`. On macOS without root, `shared`/`bridged:<iface>` need a socket_vmnet daemon from `quickchr networks create <net>` (once per network, sudo, QEMU 7.2+) or fail with `NETWORK_UNAVAILABLE`; as root, native vmnet still works (#256) |
| `extraPorts` | custom host→guest forwards — `PortMapping[]` with `proto` `"tcp"` or `"udp"`. One without a host port goes to +9 of the block, then to a second block (0.9.0+) |
| `receivePorts` | guest→host receive slots, `ReceivePort[]` (`[parseReceiveSpec("tzsp")]` gives the CLI's defaults): reserves a port per machine and adds no forward. Needs a `user` NIC (0.7.0+, #299) |
| `portBase` | first port of the 10-port block (auto-allocated if omitted: 8810 on an empty host since 0.9.0, 9100 before) |
| `excludePorts` | `ServiceName[]` to exclude (e.g. `["winbox", "api-ssl"]`) |
| `bootSize` | resize boot disk e.g. `"512M"` / `"2G"` (needs `qemu-img`; auto-converts to qcow2) |
| `bootDiskFormat` | `"raw"` by default in the library; `bootSize` implies `"qcow2"` (snapshots + resize). CLI default: `"qcow2"`. qcow2 and extra disks require `qemu-img` |
| `extraDisks` | `string[]` extra blank qcow2 disks e.g. `["512M", "1G"]` |
| `timeoutExtra` | extra ms added to the computed boot timeout, on every start since 0.7.0. On 0.6.0 and earlier it applied only when `start()` **created** the machine (#291) |
| `onProgress` | `(msg: string) => void` progress callback (debug lines only when `QUICKCHR_DEBUG=1`). `start()` and, since 0.7.0, `add()` forward it to the image logger, so a warm-cache background test boot with `onProgress` on stderr leaves no quickchr stdout. On 0.6.0 `add()` printed its image line to stdout (#290). A foreground (`background: false`) QEMU inherits stdout |
| `qemuArgs` | `string[]`, one QEMU argv element each, appended after quickchr's own (0.5.3+, #213). A lab escape hatch for QEMU surface quickchr does not model |
| `frozen` | boot held at reset (`-S`) with a gdbstub, skipping the wait; resume with `instance.continue()` (0.5.3+, #214). Not with provisioning |
| `installDeps` | deprecated and ignored since 0.5.1; never installed anything. Run `quickchr doctor` for install hints; CLI `--install-deps` errors |
| `dryRun` | print resolved options + QEMU command, don't start |

The full option set + defaults are in `StartOptions` (types.ts). Other static
entry points: `QuickCHR.add(opts)`, `QuickCHR.list()`, `QuickCHR.get(name)`
(returns a `ChrInstance` or `null`). There is no static `stop`: use
`QuickCHR.get(name)?.stop()`.

Provisioning options apply on a machine's **first boot**. Passed to `start()`
on a machine that has booted, they throw
`PROVISIONING_WINDOW_CLOSED` naming the route that still works:
`setDeviceMode()`, `installPackage()`, `license()` or (0.10.0+)
`setSecureLogin()` for their own changes, else `clean()` and then the
original `start()` again. (0.4.8 dropped them silently.) An option the machine
already has is reported as applied rather than refused.

## `ChrInstance`

**Methods:**

| Method | Purpose |
|---|---|
| `rest(path, init?)` | REST call → parsed JSON |
| `exec(cmd, opts?)` | run a CLI command/script → `{ output, via }`. `opts.via`: `auto`/`rest`/`console`/`qga`. `ssh` is in the type but still throws `EXEC_FAILED` on 0.10.0; use `centrs execute --quickchr <name> --via ssh`. Over `console`, a command that opens an interactive view (`monitor` without `once`, a pager) is `EXEC_FAILED` since 0.10.0, and one that never ends (`/ping` without `count=`) times out with `BOOT_TIMEOUT`; quickchr then sends Ctrl-C, and the error says whether the prompt came back (in our run it did, and the next exec worked) (#321, #450) |
| `continue({ wait?, timeoutExtra? })` | resume a `frozen` boot or a `pause()`d guest. For a frozen boot it waits, by default, for version-specific readiness (REST on 7.x, native-API login on 6.x) (0.5.3+) |
| `pause()` / `reset(opts?)` | 0.8.0+: `pause()` holds the guest (QEMU `stop`) with carrier up; guest calls then fail `MACHINE_PAUSED`. `reset()` cold-boots RouterOS in the same QEMU process and, by default, waits for REST (#375) |
| `link(port, "up" \| "down")` | drop or restore carrier on this machine's `etherN` (QEMU `set_link`); also a `{ ether2: "down" }` batch. Runtime only; the far end keeps carrier (0.8.0, #334) |
| `fault(port, { drop } \| null)` / `faults()` | drop `egress`, `ingress` or `both` with carrier kept; `null` clears; batch form too. Runtime only (0.8.0, #369) |
| `capture(port, "on" \| "off")` / `captureFiles()` | switch a NIC's pcap filter, and list the current file per NIC. Refused on a NIC created without `capture` (0.8.0, #338) |
| `setSecureLogin(logger?)` | add the managed `quickchr` user and verified SSH key to a running machine; repeatable (0.10.0, #280) |
| `changeNetworks({ add, remove })` / `addNetwork(n)` / `removeNetwork(nic)` | change a **stopped** machine's NICs. New NICs go last, only the last NICs can be removed, `user` never is. Before the first boot the new NIC gets the DHCP/`address` plan; on a booted machine those options are refused and `guestCommands` lists the RouterOS commands (0.10.0, #408) |
| `addReceivePort(spec)` / `removeReceivePort(name)` / `changeReceivePorts({ add, remove })` | change receive slots on a running machine, no restart (0.7.0, #299) |
| `waitForBoot(timeoutMs?)` | wait for REST on RouterOS 7 or native-API login on RouterOS 6; needed after `wait: false` (default start() already waits) |
| `waitFor(cond, timeoutMs?)` | poll an arbitrary async predicate (e.g. "/dude enabled") |
| `installPackage(names)` | one name or an array; download + install + reboot; returns names actually installed. Since 0.5.5 it refuses a stopped machine (`MACHINE_STOPPED`) or one without a `user` NIC (`NETWORK_UNAVAILABLE`) up front, and no longer reports success when activation fails: REST down before upload, or the guest not returning after the reboot, is `BOOT_TIMEOUT`; reboot HTTP 401/403 is `PROCESS_FAILED`; another non-2xx reboot response, or the guest never going down, is `REBOOT_FAILED`. It also records the step so a later `start()` with the same `packages` is a no-op (#24) |
| `availablePackages()` | package names available for this version/arch |
| `upload(local, remote?)` / `download(remote, local)` | SCP file transfer |
| `subprocessEnv()` | env vars for a child process (see below) |
| `descriptor()` | `Descriptor` (`descriptorVersion: 1`): `name`, `version`, `arch`, `status`, `pid`, `services` (`rest-api`, `native-api`, `ssh`: `url`, `port` and transport-specific `auth`; only `rest-api`'s has raw `basic` and encoded `header`, and `ssh`'s has `batchModes` plus `privateKeyPath` once the key is verified), `customForwards` (other forwards), `networks`. `quickchr inspect --json` prints the same contract. Since 0.7.0 also `hostGateway` (`{ address: "10.0.2.2", captureInterface }`, `null` with no `user` NIC) and `receive`; bind a receiver to a slot's `host:hostPort`, unconnected, and point the guest at `guestHost:guestPort` |
| `snapshot(...)` | qcow2 savevm/loadvm/list/delete |
| `qga(cmd, args?)` | QEMU Guest Agent (x86 on **Linux with KVM only**; excludes macOS/HVF and Windows) |
| `setDeviceMode(opts)` | change device-mode on a running machine; power-cycles QEMU and verifies |
| `stop()` | power cut: SIGTERM to QEMU, SIGKILL after 5s. No guest shutdown. Since 0.9.0 it waits for QEMU to exit and throws `PROCESS_FAILED` if QEMU survives SIGKILL (#145) |
| `shutdown({ timeoutMs? })` | `/system/shutdown` over REST, wait for QEMU to exit (default 10,000 ms), else a power cut. Returns `{ outcome: "guest-exited" \| "forced" \| "already-stopped", requestError? }`. An HTTP 400 `interrupted` can accompany a clean exit (#143). On RouterOS 6 the request fails with `REST_UNAVAILABLE` (in `requestError`), so it waits out `timeoutMs` and returns `forced` |
| `clean()` | reset the boot disk to the factory image and clear its credentials; also reopens the provisioning window |
| `remove()` / `destroy()` | lifecycle teardown. `remove()` stops a running QEMU, then deletes the machine and its disks; it does **not** refuse a running machine. The static `QuickCHR.removeOrphan(name)`, for a directory with no readable `machine.json`, refuses with `MACHINE_RUNNING` while that directory's QEMU is alive and deletes nothing (0.7.0, #294) |

**Properties:** `name`, `state`, `ports`, `restUrl`, `sshPort`, `portBase`,
`captureInterface` (`"lo0"` on macOS, `"any"` on Linux), `receive`
(receive slots by name, each `{ transport, host, hostPort, guestHost, guestPort }`;
0.7.0+), `hostGatewayIp`
(`"10.0.2.2"` — the host as seen from the guest). The old name
`tzspGatewayIp` was removed in 0.5.0 (#186; a deprecated alias in
0.4.8). Rename call sites to `hostGatewayIp`; the value is the same, and it
was never TZSP-specific: it carries any guest→host UDP.

### `exec` details (what you otherwise need `types.ts` for)

```ts
type ExecTransport = "auto" | "rest" | "ssh" | "console" | "qga";
interface ExecOptions { via?: ExecTransport; user?: string; password?: string; timeout?: number; }
interface ExecResult  { output: string; via: ExecTransport; }
```

- Single command per `exec()` call — RouterOS `/rest/execute` runs one script
  statement; multi-line `\n`-joined strings may silently drop after the first line.
  Call `exec()` multiple times or wrap in `:do { /cmd1; /cmd2 }`.
- `output` has CRLF line endings (RouterOS console style): strip `\r` before
  hashing or diffing.
- `via: "auto"` retries a refused or unreachable REST connection (3 retries, 2 s
  apart), then falls back to the serial console. A reset or timeout is not
  replayed, because the command may already have run (0.5.5+, #135).
- Some RouterOS commands return HTTP 200 with an error string in `output`
  (e.g. `"doAdd Agent not implemented"`); `exec()` does not parse soft errors —
  inspect `output` yourself.

### Connection surface for child processes

`subprocessEnv()` returns (keys): `QUICKCHR_NAME`, `QUICKCHR_REST_URL`,
`QUICKCHR_REST_BASE`, `QUICKCHR_SSH_PORT`, `QUICKCHR_AUTH`, and the legacy-compat
`URLBASE` (= REST base, includes `/rest`) and `BASICAUTH`. **`BASICAUTH`/
`QUICKCHR_AUTH` are raw `user:password`** — base64-encode for an
`Authorization: Basic ***` header. **⚠️ Secret-bearing output:** never log/print these
values, never include them in thrown error messages, and never commit them to
version control (including `.env`, CI logs, or debug artifacts). Prefer redaction
(`***`) in diagnostics and keep values in memory only for the minimum needed scope.
`descriptor()` throws `MACHINE_STOPPED` if the machine isn't running — check status
before using stored ports.

## Helpers for callers that boot CHRs (tests, CI)

Exported from the package root (0.10.0):

| Export | Use |
|---|---|
| `cacheAdd({ channel \| version, arch, logger? })` | download and extract one image, no machine. Returns `{ dir, version, arch, path, cacheHit }`; boot the returned `version`, not the channel |
| `cacheKey(...)` / `CACHE_VERSION_UNRESOLVED` | resolve the cache directory and version without downloading (CI cache keys) |
| `createLogger(onProgress)` | the `logger` `cacheAdd()` takes, so its output goes where `onProgress` sends it |
| `defaultBootTimeout(arch, withPackages?, accel?)` | the per-attempt boot budget `start()` uses, in ms. `accel` defaults to `"tcg"`, the slowest case; `timeoutExtra` is not included |
| `accelTimeoutFactor`, `detectAccel` | the factor and the accelerator detection behind that budget |
| `hostChrArch()` | the arch an omitted `arch` resolves to: the physical host's, also under Rosetta (0.7.0+) |
| `createNamedSocket(name, { mode, port, mcastGroup })`, `getNamedSocket`, `listNamedSockets`, `removeNamedSocket` | the library form of `quickchr networks sockets`. A link created this way is the caller's: it outlives its machines, and the caller removes it after them (0.8.0, #336) |
| `parseReceiveSpec`, `WELL_KNOWN_RECEIVE_PORTS` | receive-slot specs: `tzsp` 37008, `netflow` 2055, `ipfix` 4739, `syslog` 5514 (0.7.0) |
| `consoleExec(machineDir, command, …)` | the serial-console exec behind `exec(…, { via: "console" })`. Since 0.10.0 it takes an optional trailing `ConsoleExecOptions` (`recoverStuckConsole`, `deadline`); `exec()` turns recovery on (#450) |

A test hook's timeout must outlive quickchr's own waits (the respawn, the
failure report, the lock), or the runner cuts `start()` off before it can report
a `BOOT_TIMEOUT`. quickchr's MANUAL gives the arithmetic in
[Using quickchr in another project's tests](https://github.com/tikoci/quickchr/blob/v0.10.0/MANUAL.md#using-quickchr-in-another-projects-tests);
the SKILL body has the rules.

## Port layout

Each machine claims a block of `PORTS_PER_BLOCK` (10) host ports from a
`portBase`. Since 0.9.0 the first machine on an empty host gets **8810**,
and blocks come from an ordered list of IANA-unregistered ranges (8810–8872,
8504–8553, 8616–8664, 9451–9499, 9763–9799, 9701–9746, 6717–6766), then
10000 and up. Before 0.9.0 they started at 9100; machines created then keep
their blocks. Read ports from `instance.ports` or `descriptor()`, never a
fixed number (#407). Offsets:

| Offset | Service | Guest |
|---|---|---|
| +0 | http / WebFig / REST | 80 |
| +1 | https | 443 |
| +2 | ssh | 22 |
| +3 | api | 8728 |
| +4 | api-ssl | 8729 |
| +5 | winbox | 8291 |
| +6 | reserved: QEMU monitor (TCP on Windows) | — |
| +7 | reserved: serial console (TCP on Windows) | — |
| +8 | reserved: guest agent (TCP on Windows) | — |
| +9 | first auto-placed `extraPorts` entry | as given |

+6..+8 are reserved on every OS since 0.9.0; an explicit host port there is
`PORT_CONFLICT`. More auto-placed forwards go to a second whole block the
machine also takes (its +0..+5 and +9). Receive slots are outside the
block. Pin a service to a known host port with `--forward winbox:8291`
(CLI) or an explicit-`host` `extraPorts` entry; explicit hosts are
collision-checked against this machine's services and other machines'.

Concurrent creations get distinct auto-allocated blocks. An explicit
`portBase` that overlaps another machine's block is a `PORT_CONFLICT`,
never silently moved. (On 0.4.8 and earlier, two at once could pick the
same block — create one at a time there, or pass disjoint `portBase`
values.) See "Running several CHRs at once" in `SKILL.md`.

## Error codes

`QuickCHRError.code` is one of `ErrorCode` (types.ts). Full set:
`MISSING_QEMU`, `MISSING_FIRMWARE`, `MISSING_BUN`, `MISSING_UNZIP`,
`PORT_CONFLICT`, `BOOT_TIMEOUT`, `QGA_UNSUPPORTED`, `QGA_TIMEOUT`,
`DOWNLOAD_FAILED`, `DOWNLOAD_STALLED`, `DOWNLOAD_TOO_SLOW`, `SPAWN_FAILED`,
`MACHINE_EXISTS`, `MACHINE_NOT_FOUND`, `MACHINE_RUNNING`, `MACHINE_STOPPED`,
`MACHINE_PAUSED`, `MACHINE_LOCKED`, `INVALID_VERSION`, `INVALID_ARCH`, `INVALID_NAME`,
`INVALID_ARGUMENT`, `INVALID_DISK_SIZE`, `INVALID_SIZE_STRING`, `INVALID_NETWORK`,
`INVALID_FORWARD_SPEC`, `INVALID_RECEIVE_SPEC`, `INVALID_SETTING_KEY`, `INVALID_SETTING_VALUE`,
`PROVISIONING_VERSION_UNSUPPORTED`, `PROVISIONING_WINDOW_CLOSED`,
`REST_UNAVAILABLE`, `INSUFFICIENT_DISK_SPACE`, `STATE_ERROR`,
`EXEC_FAILED`, `PROCESS_FAILED`, `NETWORK_UNAVAILABLE`, `REBOOT_FAILED`,
`PERMISSION_DENIED`. Added since 0.4.8:

- `PROVISIONING_WINDOW_CLOSED` (0.5.0): a provisioning option on a machine that has
  already booted.
- `REST_UNAVAILABLE` (0.5.0): a REST operation (`exec`, `rest()`) on RouterOS 6.
- `REBOOT_FAILED` (0.5.5): `installPackage()`'s activating reboot got a non-2xx
  response other than 401/403, or the guest never went down for it.
- `PERMISSION_DENIED` (0.6.0): `stop`, `shutdown`, `remove` (and `destroy`),
  `clean` or `setDeviceMode()` on a machine whose QEMU another user owns (for example one
  started with `sudo`). The hint runs the command as that user against the same
  data dir (#259).
- `INVALID_RECEIVE_SPEC` (0.7.0): a `receivePorts` entry or `--receive` spec
  quickchr cannot record (#299).
- `MACHINE_PAUSED` (0.8.0): `rest()`, `exec()` or `qga()` on a machine
  `pause()` paused; it fails at once instead of timing out. `continue()`
  first (#375).

Codes whose meaning widened since 0.6.0:

- `PROCESS_FAILED` (0.9.0): `stop`, `remove`, `clean` and `shutdown()` also
  throw it when QEMU is still running 5 s after SIGKILL, where they used to
  report success (#145).
- `MACHINE_RUNNING` (0.7.0): `QuickCHR.removeOrphan()` refuses while the
  orphan directory's QEMU is alive (#294); instance `remove()` stops QEMU
  instead. `changeNetworks()` refuses a running machine (0.10.0).
- `MACHINE_LOCKED` (0.10.0): a `start` that waited out a concurrent `clean`
  of the same machine now fails with it, where it booted without the
  first-boot setup (#447). Run `start` again.
- `INVALID_NETWORK` (0.9.0): an `mcast` NIC on Windows; (0.10.0) a `user` NIC
  not first on a waiting first boot, and NIC options a booted machine can't apply.
- A console `exec` that times out reports `BOOT_TIMEOUT` on 0.10.0, with
  text saying whether the console came back after the Ctrl-C.

`STATE_ERROR` also covers a relative `QUICKCHR_DATA_DIR`, refused since 0.6.0
(#276), and a name that matches two saved machines only by case (0.9.0).

`BOOT_TIMEOUT` cleanup: quickchr stops QEMU first. 0.5.0 removes a
machine this call created, resets one `add()` created that never booted, and
preserves one that booted before. (0.4.8 removed the machine in every
case, even one that had booted before.) `QUICKCHR_PRESERVE_ON_FAILURE=1` keeps the
machine in every case (#182, #189).

`MACHINE_LOCKED` means another operation holds that machine's lock. The
message names it, with its pid and how long it has held the lock. `stop`, `clean`
and `remove` wait for it, except for a machine running in the foreground, which holds
the lock until its VM exits. A second `start` of the same machine never waits.

Frequently seen in grounding: `MISSING_QEMU`, `PORT_CONFLICT`, `BOOT_TIMEOUT`,
`DOWNLOAD_FAILED`, `SPAWN_FAILED`, `MACHINE_EXISTS`, `MACHINE_STOPPED`,
`INVALID_FORWARD_SPEC`, `INVALID_NETWORK`, `PROVISIONING_VERSION_UNSUPPORTED`,
`PROVISIONING_WINDOW_CLOSED`, `QGA_UNSUPPORTED`.

## CLI ↔ library parity

| CLI | Library |
|---|---|
| `quickchr add --name <name> …` | `QuickCHR.add({ name, … })` (no boot) |
| `quickchr start <name> …` | `QuickCHR.start({ name, … })` |
| `--forward <spec>` (repeatable) | `extraPorts` (`parseForwardSpec` / `expandForwardSpec`) |
| `--add-network <spec>` (repeatable) | `networks` |
| `quickchr exec <name> "<cmd>"` | `instance.exec(cmd)` |
| `quickchr inspect/env <name>` | `instance.descriptor()` / `subprocessEnv()` |
| `quickchr list` | `QuickCHR.list()` |
| `quickchr stop <name>` | `instance.stop()` |
| `quickchr shutdown <name> [--timeout <s>]` | `instance.shutdown({ timeoutMs })` (milliseconds) |
| `quickchr start --no-wait` | `QuickCHR.start({ wait: false })` |
| `quickchr set <name> --device-mode…` | `instance.setDeviceMode(opts)` |
| `quickchr set <name> --package <pkg>` (0.5.5+) | `instance.installPackage(names)` |
| `quickchr start --frozen` / `quickchr continue <name>` | `QuickCHR.start({ frozen: true })` / `instance.continue()` |
| `quickchr cache add` / `cache key` | `cacheAdd()` / `cacheKey()` |
| `--no-identity` (0.7.0+) | `identity: false` |
| `--receive <spec>` / `set --receive`, `--no-receive <name>` (0.7.0+) | `receivePorts` / `addReceivePort()`, `removeReceivePort()`, `changeReceivePorts()` |
| `--add-network <spec>,speed=…,duplex=…,capture=…,capture-dir=…` (0.8.0+) | `networks: [{ type, speed, duplex, capture }]` |
| `--add-network <spec>,dhcp=…,route-distance=…,default-route=…,address=…` (0.10.0+) | `networks: [{ type, dhcp, routeDistance, defaultRoute, address }]` |
| `quickchr pause` / `continue` / `reset <name>` (0.8.0+) | `instance.pause()` / `continue()` / `reset()` |
| `quickchr set <name> --link etherN=up\|down` (0.8.0+) | `instance.link()` |
| `quickchr set <name> --fault etherN=egress\|ingress\|both\|none` (0.8.0+) | `instance.fault()` / `faults()` |
| `quickchr set <name> --capture etherN=on\|off` (0.8.0+) | `instance.capture()` / `captureFiles()` |
| `quickchr networks sockets` / `sockets create\|remove` | `listNamedSockets()` / `createNamedSocket()` / `removeNamedSocket()` (0.8.0+) |
| `--no-network` | `networks: []` |
| `quickchr set <name> --secure-login` (0.10.0+) | `instance.setSecureLogin()` |
| `quickchr set <name> --add-network` / `--remove-network` (0.10.0+) | `instance.addNetwork()` / `removeNetwork()` / `changeNetworks()` |
| `quickchr exec <name> --via console` | `instance.exec(cmd, { via: "console" })` (the CLI accepts it, though `exec --help` lists only `auto`, `rest`, `qga`, quickchr#459) |

Run the CLI without installing: `bunx @tikoci/quickchr@0.10.0 <cmd>`.
