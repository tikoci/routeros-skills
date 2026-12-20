---
name: routeros-container
description: "RouterOS /container subsystem for running OCI containers on MikroTik devices. Use when: enabling containers on RouterOS, setting up VETH/bridge networking for containers, managing container lifecycle via CLI or REST API, building OCI images for RouterOS, configuring container environment variables, troubleshooting container issues, or when the user mentions RouterOS container, /container, VETH, device-mode container, or MikroTik Docker."
---

# RouterOS Container Subsystem

## Overview

RouterOS 7.x includes a container subsystem (`/container`) that runs OCI-compatible container images directly on MikroTik hardware. It is NOT Docker — it's MikroTik's own implementation with significant differences.

**Requirements:**

- RouterOS 7.x with `container` extra package installed
- Device-mode must be enabled (requires physical access for initial setup)
- Sufficient storage (external USB disk recommended, 100+ MB/s, 10K+ random IOPS)
- ARM, ARM64, or x86 architecture (MIPS not supported for containers)

## Device-Mode — Physical Access Required

Container support is gated behind device-mode, which requires physical confirmation (reset button press or power cycle) to enable:

```routeros
# Enable container mode
/system/device-mode/update mode=advanced container=yes

# After executing: physically confirm within activation-timeout
# - Press reset button, OR
# - Power cycle the device
```

Device-mode is a general RouterOS security feature — not container-specific. It gates many features (scheduler, fetch, sniffer, etc.) across four modes (`home`, `basic`, `advanced`, `rose`) with device-dependent factory defaults.

For the full feature matrix, modes, update properties, and physical confirmation details: see the [Device-mode reference](../routeros-fundamentals/references/device-mode.md) in the `routeros-fundamentals` skill.

**Mode script bypass (7.22+):** During netinstall, a mode script (`-sm`) can set device-mode on first boot, automatically triggering a reboot. See the `routeros-netinstall` skill.

## Installing the Container Package

```routeros
# Check if container package is already installed
/system/package/print where name=container
```

**Method 1: Upload .npk file + apply-changes** (offline)

```sh
# Upload via SCP (or Winbox drag-and-drop, or WebFig file upload)
scp container-7.22-arm64.npk admin@router:/
```

```routeros
# Apply changes (triggers reboot AND activates — /system/reboot does NOT work!)
/system/package/apply-changes
```

⚠️ **Critical: `/system/package/apply-changes` was added in RouterOS 7.18.** On 7.18+, always use it — a plain `/system/reboot` discards uploaded packages. On versions <7.18, `/system/reboot` IS the correct (and only) method. (Lab-verified: 7.22.1 uses apply-changes, 7.10 requires reboot. Version check via rosetta command tree.)

**Method 2: Online package update** (requires internet)

```routeros
/system/package/update check-for-updates
/system/package/update install
```

This downloads and installs all available updates including extra packages. To enable a specific package already uploaded but not active, use `/system/package/enable container` then `/system/package/apply-changes`.

## Networking Setup

### VETH (Virtual Ethernet)

Containers connect to RouterOS networking via VETH interfaces:

```routeros
# Create VETH pair
/interface/veth/add name=veth-myapp address=172.17.0.2/24 gateway=172.17.0.1

# The VETH name IS the container's interface name (RouterOS 7.21+)
```

### Bridge Setup

```routeros
# Create a bridge for containers
/interface/bridge/add name=containers

# Add VETH to the bridge
/interface/bridge/port/add bridge=containers interface=veth-myapp

# Assign IP to bridge (acts as gateway for containers)
/ip/address/add address=172.17.0.1/24 interface=containers
```

### NAT / Firewall

```routeros
# Masquerade container traffic for internet access
/ip/firewall/nat/add chain=srcnat action=masquerade src-address=172.17.0.0/24

# Port forwarding from host to container
/ip/firewall/nat/add chain=dstnat action=dst-nat \
  dst-port=8080 protocol=tcp to-addresses=172.17.0.2 to-ports=80

# Allow container bridge in interface list (if firewall restricts)
/interface/list/member/add list=LAN interface=containers
```

### Layer 2 Networking (Bridge Mode)

For containers that need to be on the same L2 network as physical interfaces (e.g., netinstall):

```routeros
# Add both physical port and VETH to the same bridge
/interface/bridge/port/add bridge=mybridge interface=ether5
/interface/bridge/port/add bridge=mybridge interface=veth-netinstall
```

This gives the container direct L2 access to devices on ether5.

## Environment Variables and Mounts

There are two ways to attach env vars and mounts to a container (from 7.21+):

### Inline (preferred for 7.21+)

Set `env=` and `mount=` directly on `/container/add` — keeps the container self-contained:

```routeros
# Inline env vars and mount (7.21+)
/container/add remote-image=pihole/pihole:latest interface=veth1 \
  env="TZ=Europe/Riga,WEBPASSWORD=secret" \
  mount="src=disk1/pihole,dst=/etc/pihole" \
  root-dir=disk1/images/pihole logging=yes
```

This is also how `/app` YAML works under the hood — inline is the modern pattern and easier for automation (no separate linked objects to manage).

### Named Lists (works across all versions)

Create env vars and mounts as separate objects, then reference by name:

```routeros
# Create named env list (7.20+ — the 'list=' property groups envs together)
/container/envs/add list=MYAPP key=TZ value="Europe/Riga"
/container/envs/add list=MYAPP key=WEBPASSWORD value="secret"

# Create named mount
/container/mounts/add name=appdata src=disk1/appdata dst=/data

# Reference from container (7.20+ uses 'envlists=', pre-7.20 used 'envlist=')
/container/add file=myimage.tar interface=veth1 \
  envlists=MYAPP mountlists=appdata root-dir=disk1/myapp
```

**Best practice:** Always place container volumes on external disk (`disk1/`), never on internal flash storage.

### Property Name History

The naming of env/mount reference properties changed at version boundaries:

| Version | Env list grouping (`/container/envs/add`) | Container env reference (`/container/add`) | Container mount reference |
|---|---|---|---|
| Pre-7.20 | `key=`, `value=` only (no grouping property) | *(no env reference property)* | *(not available)* |
| 7.20 | `list=` added | `envlists=` (plural) added | *(not available)* |
| 7.21+ | `list=` | `envlists=` + inline `env=` | `mountlists=` + inline `mount=` |

> **Version note:** Property names for 7.20+ are confirmed against `/console/inspect` command tree data. Pre-7.20, `/container/envs/add` had only `key` and `value` with no grouping mechanism; `/container/add` had no env reference property. Inline `env=` and `mount=` were added at 7.21.

## Container Image Formats

RouterOS accepts container images in these formats:

### Option A: Pull from Registry

```routeros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=disk1/pull
/container/add remote-image=library/alpine:latest interface=veth-myapp
```

### Option B: Import Local Tar File

Upload a Docker v1 tar to the router, then:

```routeros
/container/add file=myimage.tar interface=veth-myapp
```

### OCI Image Requirements for Local Import

RouterOS's container loader has specific requirements for local tar files:

1. **Single layer only** — multi-layer images are not supported
2. **No gzip compression** — layers must be uncompressed tar
3. **Docker v1 manifest format** — `manifest.json` + `config.json` + one layer tar
4. **Name the layer `<sha256>.tar`** — the hex sha256 of the uncompressed layer tar, the same value as its `rootfs.diff_ids` entry. Of the layer paths tested on a hand-built single-layer tar, it is the only one that imported on all of 7.24.8, 7.25.3 and 7.26rc2

```text
myimage.tar
├── manifest.json    # [{"Config":"config.json","RepoTags":["name:tag"],"Layers":["<sha256>.tar"]}]
├── config.json      # {"architecture":"arm64","os":"linux","config":{...},"rootfs":{"type":"layers","diff_ids":["sha256:<sha256>"]}}
└── <sha256>.tar     # Uncompressed tar of the full filesystem
```

On 7.26rc2, RouterOS appears to take the layer's expected digest from the layer file's name, without `.tar`, and compare it with the layer's sha256. A layer stored as `layer/layer.tar` or `<sha256>/layer.tar` failed there with `layer digest mismatch`, even with a correct `diff_ids` entry, while 7.24.8 and 7.25.3 imported both. A top-level `layer.tar` was not tested; name the layer `<sha256>.tar` rather than rely on it. So a hand-built tar that imported on 7.25.3 failed on 7.26rc2. The same hand-built tar with its layer at `blobs/sha256/<sha256>` (the OCI-layout path) was refused with `unexpected layer` on all three. Separately, 7.25.1 refused the OCI-layout tar that a current `docker save` writes, with `no config found in manifest`. Measured on CHR x86 7.24.8, 7.25.3 and 7.26rc2 (container package, `device-mode container=yes`) by tikoci/centrs, whose fixture README has a byte-reproducible Python generator for the working layout ([`test/fixtures/container/README.md`](https://github.com/tikoci/centrs/blob/a6956d9ff9df9fdcfe941cff36206251f0488121/test/fixtures/container/README.md), [#90](https://github.com/tikoci/routeros-skills/issues/90)). The 7.26 changelog only says "container: improve import stability" (7.26beta7).

These constraints are the key difference from standard OCI images — most base images from public registries already meet requirement 1 and 2 via registry pull; a hand-built local tar should follow all four. Only item 4 was measured across versions for this skill (one uncompressed layer; multi-layer and gzip archives were not part of that test).

## Container Lifecycle

### CLI

```routeros
# Create container (7.21+ inline syntax)
/container/add file=myimage.tar interface=veth-myapp \
  env="MY_VAR=hello" mount="src=disk1/appdata,dst=/data" \
  root-dir=disk1/myapp logging=yes

# Start
/container/start [find tag~"myapp"]

# Stop
/container/stop [find tag~"myapp"]

# View status
/container/print

# View logs (if logging=yes)
/log/print where topics~"container"

# Remove (must be fully stopped first)
/container/remove [find tag~"myapp"]
```

### REST API

```typescript
const base = "http://192.168.1.1/rest";
const auth = { headers: { Authorization: `Basic ${btoa("admin:")}` } };

// List containers
const containers = await fetch(`${base}/container`, auth).then(r => r.json());

// Start container by ID
await fetch(`${base}/container/start`, {
  method: "POST", ...auth,
  headers: { ...auth.headers, "Content-Type": "application/json" },
  body: JSON.stringify({ ".id": "*1" }),
});

// Check status — on 7.25.3 the state is a flag key with the string "true",
// present only when set: "running", "stopped". A container with a health check
// never sets "running"; the REST keys for its health states have not been
// read, so this test covers containers without a check
const status = await fetch(`${base}/container/*1`, auth).then(r => r.json());
if (status.running === "true") { /* up */ }

// Stop container
await fetch(`${base}/container/stop`, {
  method: "POST", ...auth,
  body: JSON.stringify({ ".id": "*1" }),
});

// Delete — must be fully stopped. Poll and retry. 7.25.3 sets "stopped";
// running === "false" is kept for releases that may still report it (not
// rechecked before 7.25.3)
async function deleteContainer(id) {
  for (let i = 0; i < 5; i++) {
    const c = await fetch(`${base}/container/${id}`, auth).then(r => r.json());
    if (c.stopped === "true" || c.running === "false") {
      const res = await fetch(`${base}/container/${id}`, { method: "DELETE", ...auth });
      if (res.ok) return;
      // fetch resolves on HTTP errors: retry, then give up below
    }
    await new Promise(r => setTimeout(r, 3000));
  }
  throw new Error("Container was not stopped and deleted in time");
}
```

### REST API Gotchas for Containers

- **The state is a flag key, present only when set.** On 7.25.3 x86 over REST, a running container had `"running": "true"`, and a stopped one `"stopped": "true"` with **no `running` key at all**, so `running === "false"` never matches there.[^rest-state] Earlier versions of this skill said to poll `running` until `"false"`; which releases reported that wasn't rechecked, so test both, as the example does. `/container/print where …` also offers `starting`, `stopping`, `starting-with-healthcheck`, `healthy` and `unhealthy`. Values are strings, not booleans
- **A health check replaces `running`.** In `print`, such a container shows `starting-with-healthcheck`, then `healthy` or `unhealthy`, and never `running`, so a poll for `running` never matches it. The REST key names for those states haven't been read yet ([references/privileges-and-kernel.md](./references/privileges-and-kernel.md#health-checks))
- **Delete while stopping = HTTP 400** — poll until the container is stopped before DELETE
- **Stop is SIGKILL unless PID 1 catches the stop signal.** On CHR 7.25, RouterOS checked PID 1's `SigCgt` (in `/proc/1/status`) for the configured stop signal, SIGTERM by default, and when that bit was clear it logged `signal 15 (Terminated) not caught, kill immediately` and sent SIGKILL. tini, which blocks signals rather than catching them, was killed this way. Measured by tikoci/app-t3code ([`docs/research/2026-11-routeros-sigterm`](https://github.com/tikoci/app-t3code/tree/037158bbf3c4776cf2be65b03e1d9a2536bceb67/docs/research/2026-11-routeros-sigterm))
- **`file=` for local tar**, `remote-image=` for registry pull
- **Container `envlists=`** (plural, 7.20+) references the env list name — note the plural. Pre-7.20 used `envlist=` (singular). See env/mount version history above.

## Container Properties (from 7.22)

Selected properties from `/container/add`. This is **not exhaustive** — use `rosetta` MCP tools (`routeros_command_tree` at `/container/add`) for the full list on a specific version.

| Property | Description |
|---|---|
| `interface` | VETH interface |
| `env` | Inline environment variables (7.21+). Comma-separated `KEY=value` pairs |
| `envlists` | Named env list reference (7.20+). See env/mount section above |
| `mount` | Inline volume mount (7.21+). `src=host/path,dst=/container/path` |
| `mountlists` | Named mount list reference (7.21+). See env/mount section above |
| `root-dir` | Storage location for container filesystem |
| `file` | Container tar file (local import) |
| `remote-image` | Container image name (registry pull) |
| `cmd` | Override container CMD |
| `entrypoint` | Override container ENTRYPOINT |
| `hostname` | Container hostname |
| `dns` | DNS server for container |
| `logging` | Enable container stdout/stderr to RouterOS log (`yes`/`no`) |
| `start-on-boot` | Auto-start container on device boot (`yes`/`no`) |
| `workdir` | Override working directory |
| `name` | Container name (for `[find where name=...]`) |
| `devices` | Meant to pass through the router's PCI or SCSI hardware (7.20+; completion offers PCI addresses), not Docker-style `/dev` nodes. On the 7.25.3 CHR no device could be passed; untested on hardware[^lab] |
| `cpu-list` | CPU core affinity |
| `memory-high` | RAM usage limit in bytes |

## Privileges and Kernel Limits Inside a Container

A RouterOS container doesn't behave like a Docker container with Docker's
defaults. Check these before running network tools in one (measured on
7.25.3 x86; arm64 and physical routers not yet).[^lab] Details, tables and
evidence: [references/privileges-and-kernel.md](./references/privileges-and-kernel.md).

- **Changing the container's own network needs root, and privileged mode
  doesn't help.** Root in the container has every capability, with or
  without `privileged=yes`; any other user has none, apart from a binary
  root marked with `setcap` (next rule). Run those steps with
  `/container/shell <name> user=root cmd="…"`. Any user can still make a
  `veth` pair or a tun in a new user and network namespace of its own
  (`unshare -U -r -n`), which can't reach the container's interface.
- **A user other than root gets no raw sockets and no ports below 1024.**
  It gets `ping` only in an unprivileged container and with gid 65534. A
  binary that root marked with `setcap` on the container's root filesystem
  keeps that capability for any user: tested for `ping` and for capture
  and scan tools, not for low ports. Volumes mounted `nosuid`, as the
  tested `/app` volume was, ignore file capabilities.
- **The router's kernel decides which interfaces exist.** VXLAN is the one
  kernel tunnel; there's no kernel WireGuard, IPsec, GRE, L2TP or VLAN. Use
  user-space tunnels over `/dev/net/tun`, which every container has:
  OpenVPN, strongSwan with `kernel-libipsec`, `wireguard-go`, ZeroTier.
- **PPP needs a VM, or (untested) a privileged container.** An
  unprivileged container has no `/dev/ppp`, so `pppd`-based clients (SSTP,
  L2TP, PPPoE, PPTP) can't run in it. A privileged one had `/dev/ppp`, but
  no PPP session was tried there.
- **Shape traffic with RouterOS queues.** Of the qdiscs tried, only `pfifo`
  works in a container: no `netem`, `tbf` or `htb`. RouterOS queues limit
  rate; emulating delay or loss there wasn't verified.
- **An `/app` reaches routers beyond the host as the host.** Its dynamic
  masquerade gives the container's outgoing flows the host's address, so
  configure far peers with that. btest UDP `receive` and VXLAN to a far
  router break on it; the fix is in the reference.
- **Health checks differ from Docker's:** the state replaces `running` (see
  the REST gotchas above), timed-out checks aren't killed, and `CMD` forms
  are split at every comma.

## Architecture Mapping

When pulling from registries or building images, map RouterOS architecture to Docker platform:

| RouterOS `architecture-name` | Docker Platform |
|---|---|
| `arm` | `linux/arm/v7` |
| `arm64` | `linux/arm64` |
| `x86` | `linux/amd64` |

Query the router's architecture:

```typescript
const resource = await fetch(`${base}/system/resource`, auth).then(r => r.json());
const arch = resource["architecture-name"]; // "arm64", "arm", "x86"
```

## /app System (7.21+/7.22+)

RouterOS 7.21 introduced the `/app` path (built-in app listing). Full YAML app creation (`/app/add`) was added in 7.22. See the `routeros-app-yaml` skill for the full YAML specification.

### /app vs Manual Container Setup

Use manual `/container` setup when you need full VETH/bridge/L2 control, such as netinstall, DHCP relay, or other raw L2 workflows. Use `/app` YAML for standard multi-container applications that fit RouterOS app networking and port-forwarding conventions.

## Additional Resources

**Related skills:**

- For netinstall and device-mode automation: see the `routeros-netinstall` skill
- For the /app YAML format: see the `routeros-app-yaml` skill
- To try a container or /app on a disposable CHR (container package, device-mode and an app disk at first boot): see the `routeros-tikoci-quickchr-cli` skill, "/app and containers on a CHR"
- For general RouterOS fundamentals (CLI, REST, scripting): see the `routeros-fundamentals` skill

**MCP tools:**

- For RouterOS documentation and property lookups: use the `rosetta` MCP server tools (`routeros_search`, `routeros_get_page`, `routeros_search_properties`)

**External docs:**

- MikroTik official docs: <https://help.mikrotik.com/docs/spaces/ROS/pages/84901929/Container>

[^lab]: tikoci/app-t3code #7 lab, December 2026: RouterOS 7.25.3 x86_64 CHR under KVM, `alpine:3.22` unprivileged and `privileged=yes`, a Debian-based `/app`, and a second CHR as the protocol peer. Probes, transcripts and write-up: [docs/research/2026-12-routeros-container-lab](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md).
[^rest-state]: Checked 2026-12-20 on a 7.25.3 x86 CHR with `centrs api <chr> container --via rest-api`: a running `/app` container returned `"running": "true"`; two stopped plain containers returned `"stopped": "true"` and no `running` key. The `where` flag list is from `/console/inspect request=completion input="/container/print where "` in the [#7 lab, phase 2](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/results/7.25.3-x86-chr-healthcheck.txt).
