---
name: routeros-app-yaml
description: "RouterOS /app YAML format for container applications (7.21+ builtin app, 7.22+ custom YAML creation). Use when: writing or validating RouterOS /app YAML files, working with MikroTik container apps, building docker-compose-like definitions for RouterOS, creating /app store schemas, debugging /app validation errors, or when the user mentions /app, tikapp, or RouterOS container YAML."
---

# RouterOS /app YAML Format (7.21+)

RouterOS 7.21 introduced the `/app` path (built-in app listing and management). The full YAML app creation feature (`/app/add`) appeared in **7.22** (first seen in 7.22beta5). Think of it as MikroTik's opinionated alternative to `docker-compose` — but it is NOT docker-compose, with significant differences.

## What /app Is

The `/app` subsystem lets users define one or more containers as a single "application" in YAML. RouterOS parses the YAML, creates containers, volumes, networks, and config files, then manages the lifecycle.

**Key concepts:**

- Each `/app` is defined by a YAML document with services, configs, volumes, and networks
- The YAML is loaded into RouterOS as text, via CLI (`/app/add yaml=...`) or REST (`PUT /rest/app` with `{"yaml": "..."}`). 7.24.5 and 7.25.1 have no `yaml-url` parameter on `/app/add`, so fetch the YAML first (see [Lifecycle](#lifecycle-on-the-router))[^chr-app]
- Built-in apps ship with RouterOS (visible at `GET /rest/app`)
- Custom apps are added from YAML text (fetched from a URL or written inline)
- App stores (`app-store-urls=`) provide curated collections

## Critical Differences from docker-compose

| Feature | docker-compose | RouterOS /app |
|---|---|---|
| Port format | `host:container[/protocol]` | Two styles (see below) |
| Environment | `KEY=value` or list | Same, but placeholders expand |
| Volumes | Named or bind mounts | Subset — no bind mount options |
| Networks | Full docker network model | Simplified — name + external |
| Build | Full Dockerfile support | Minimal (context + dockerfile) |
| Configs | Docker configs API | Inline `content` only |
| Deploy/resources | Yes | No — not supported |
| Top-level `version:` | Deprecated (was required) | Not used |
| File extension | `.yml` / `.yaml` | `.tikapp.yaml` (convention) |

## Top-Level Properties

| Property | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Unique identifier for the /app |
| `descr` | string | No | Human-readable description shown in app UI |
| `page` | string (URI) | No | Project homepage URL |
| `category` | string (enum) | No | App store classification |
| `icon` | string (URI) | No | Icon URL (shown in WebFig with `show-in-webfig=yes`) |
| `default-credentials` | string or null | No | `username:password` shown in UI |
| `url-path` | string | No | URL path suffix for browser access (e.g., `/admin`) |
| `credentials` | string | No | Credential hint (alternative to default-credentials) |
| `option` | boolean | No | Whether app is optional |
| `auto-update` | boolean | No | Pull and restart containers on every boot |
| `services` | object | **Yes** | Container service definitions (≥1 required) |
| `volumes` | object | No | Named volume declarations |
| `networks` | object | No | Network declarations |
| `configs` | object | No | Config file declarations with inline content |
| `secrets` | object | No | Secrets RouterOS generates, referenced as `[secret:name]` (7.23+) |

### Category Values (Exhaustive)

```text
productivity, storage, networking, development, communication,
file-management, search, video, media, media-management,
home-automation, monitoring, database, automation, ai,
messaging, radio, security, business
```

New categories appear when MikroTik adds built-in apps. The CI schema validation catches these.

## Service Properties

Each key under `services:` defines one container. Required property: `image`.

| Property | Type | Description |
|---|---|---|
| `image` | string | Container image (omit registry to use `/container/config`'s `registry-url`) |
| `container_name` | string | Explicit name in Compose. On 7.25.3 `/app` ignored it: the container was still `app-<app name>`[^lab-health] |
| `hostname` | string | Container hostname |
| `entrypoint` | string or string[] | Override default entrypoint |
| `command` | string or string[] | Override default command |
| `ports` | array | Port mappings (see format section) |
| `environment` | object or array or null | Environment variables (`KEY=value` list or `{KEY: value}` map) |
| `volumes` | array of strings | Volume mounts (e.g., `my-vol:/data`) |
| `configs` | array of objects | Config file placements (`{source, target, mode}`) |
| `restart` | enum | `no`, `always`, `on-failure`, `unless-stopped`. On 7.25.3 none reached the container (`restart-policy` stayed `no`); `/app` restarts an enabled app's container itself, about 10 s after any exit[^lab-health] |
| `depends_on` | array or object | Service dependency ordering |
| `devices` | array of strings | Device mappings passed to container |
| `user` | string | User to run container as |
| `privileged` | boolean | 7.25.2+ (checked on 7.25.2 and 7.26beta7): `true` makes the service's container privileged; 7.24.7 ignores the key, and `yes` silently stays unprivileged. It widens `/dev` but grants no capability (see `routeros-container`)[^privileged] |
| `security_opt` | array of strings | Security options |
| `shm_size` | string | Shared memory size |
| `stop_grace_period` | string or int | Time before SIGKILL |
| `ulimits` | object | Resource limits (e.g., `nofile: {soft: 65536, hard: 65536}`) |
| `build` | object or string | Build configuration (context, dockerfile, args) |
| `healthcheck` | object | Health check: `test`, `interval`, `timeout`, `retries`, `start_period`, and on 7.25.3 also `start_interval` and `disable`. A list `test` is stored comma-joined and later split at every comma, so avoid commas inside a `CMD-SHELL` command. Health shows on the container, not the app (see `routeros-container`)[^lab-health] |
| `stdin_open` | boolean | Keep stdin open |
| `expose` | array | Internal ports (not published to host) |
| `secrets` | array of strings | Secrets to expose |
| `attach` | boolean | Attach to stdio |

## Port Format — Two Styles

RouterOS reads two string styles, plus long (object) syntax. Built-in apps from 7.23beta2 use the colon style with `:tcp`. **Use `/udp` for UDP:** `host:container/udp` is the only string form that mapped UDP on every build tested (7.24.7, 7.25.2, 7.26beta7 and 7.26beta8).[^ports]

**Never put an address in front of a port.** On CHR 7.24.5 x86, RouterOS took the first octet as the published port and shifted every other field left: `"192.168.88.1:8088:8080/tcp:web"` became a live dstnat rule on `dst-port=192` with the label `8080/tcp`, and the colon style was parsed the same wrong way (checked at the parse layer). A field report on an RB5009 (7.22+) hit the slash-style case.[^ip-prefix] 7.26beta8 refuses an IP prefix, and a `[placeholder]` in a port field, outright.[^ports] `/app` publishes ports on the router's own address. The manual's port syntax has no IP field either.[^manual-apps] The strict restraml schema rejects an IP prefix since [tikoci/restraml#107](https://github.com/tikoci/restraml/pull/107).

### Slash style (all versions)

```text
host_port:container_port[/tcp|/udp][:label]
```

```yaml
ports:
  - "8080:80/tcp"
  - "8443:443/tcp:https"
  - "53:53/udp:dns"
```

### Colon style (7.23+)

```text
host_port:container_port[:label][:tcp]
```

```yaml
ports:
  - "8080:80:web:tcp"
  - "8443:443:https:tcp"
```

Only a trailing `:tcp` is read as a protocol, and TCP is the default anyway. **A trailing `:udp` does not select UDP:** on each build tested (7.24.7, 7.25.2, 7.26beta7 and 7.26beta8), `8080:80:web:udp` showed a TCP mapping in the app's `firewall-redirects`, and in `8080:80:udp` the `udp` became the label and the mapping was TCP. On 7.26beta8 the live dst-nat rule was TCP as well.[^ports] Whether MikroTik meant `:udp` to work is unknown; no built-in app uses it.

### Bare container port

`8080` or `8080/tcp` mapped host port 8080 to container port 8080 on each build tested. `8080/udp` mapped TCP on 7.24.7, 7.25.2 and 7.26beta7, and UDP on 7.26beta8.[^ports]

### Port ranges (7.26beta8+)

7.26beta8 added ranges ("app - add port range support in app YAML"):

```yaml
ports:
  - "8000-8010:8000-8010/udp:media"   # UDP range with a label
  - "8000-8010:9000-9010"             # different ports, same length
  - "8000-8010"                       # bare container range
```

Long syntax takes a range in both `target` and `published`. A range on one side only, ranges of unequal length and descending ranges are refused. On 7.24.7, 7.25.2 and 7.26beta7 a range was accepted, but the app's `firewall-redirects` held only its first port.[^ports]

### What 7.26beta8 refuses

7.26beta8 tightened the port parser. It refuses each of these, which 7.24.7, 7.25.2 and 7.26beta7 accepted but mapped wrongly:[^ports]

- an IP prefix (see above);
- a `[placeholder]` port such as `[accessPort]:80`, which made no redirect at all on the older builds;
- port 0 or a port above 65535;
- a one-sided, unequal or descending range;
- a long-syntax entry without `published`, which got host port 0 on the older builds.

### Long-form (object) syntax

```yaml
ports:
  - target: 80
    published: 8080
    protocol: tcp
    name: web
    app_protocol: http
```

Long syntax `protocol: udp` mapped UDP on 7.26beta8 and TCP on 7.24.7, 7.25.2 and 7.26beta7.[^ports] 7.26beta8 requires `published`.

Name the intended web port `web`; otherwise RouterOS uses the first TCP mapping as the web port. The web port gets a UI URL, and with `use-https=yes` a reverse-proxy rule on the cloud hostname. If nothing listens on the web port inside the container, the app stays in `starting`.[^manual-apps]

## Placeholders

RouterOS expands these placeholders at deploy time:

| Placeholder | Expands to |
|---|---|
| `[accessIP]` | IP address or hostname used to reach the app from outside |
| `[accessPort]` | Router port mapped to the app's web interface |
| `[accessProto]` | `http` or `https` |
| `[containerIP]` | IP address assigned to the container |
| `[containerInterface]` | Name of the VETH interface inside the container (at most 15 characters) |
| `[routerIP]` | Router IP set in `/app/settings router-ip` |
| `[networkRouterIP]` | Router's IP address on the app network |
| `[env:variable]`, `[env:service:variable]` | Another environment variable of the app or of one service |
| `[secret:name]` | A value from the app-level `secrets:` section (see below) |

The manual lists environment values and the default-credentials field as the places placeholders expand.[^manual-apps] 7.26beta8 refuses a placeholder in a port field, and 7.24.7, 7.25.2 and 7.26beta7 made no redirect for one.[^ports] Expansion in config content isn't documented or verified; test it before relying on it.

## Secrets

Since 7.23, declare secrets at app level and reference them as `[secret:name]`, or list them under a service to get a file at `/run/secrets/<name>`. RouterOS generates the value when the app runs.[^manual-apps]

```yaml
secrets:
  db_password:
services:
  db:
    image: docker.io/postgres:17
    environment:
      POSTGRES_PASSWORD: "[secret:db_password]"
```

Don't put passwords or keys in `environment:` as literals. Custom-app YAML is router configuration and appears in `/export` (7.23 changelog: "fixed YAML not exported for custom apps"; also the RB5009 field report).[^ip-prefix]

## Configs (Inline Files)

Top-level `configs:` declares config content; services reference them:

```yaml
configs:
  my-config:
    content: |
      server {
        listen 80;
        server_name app.example.lan;
      }

services:
  web:
    image: nginx:alpine
    configs:
      - source: my-config
        target: /etc/nginx/conf.d/default.conf
        mode: 0644
```

## Volumes and Networks

```yaml
volumes:
  app-data: {}      # Named volume (null or empty object)

networks:
  app-net:
    name: my-network
    external: true   # Use existing RouterOS network
```

## Store Schema (app-store-urls)

RouterOS can load app collections from URLs configured via `app-store-urls=`. The store format is simply a **YAML array** of /app definitions:

```yaml
- name: app-one
  services:
    web:
      image: nginx:alpine
- name: app-two
  services:
    db:
      image: postgres:16
```

Store files use the `.tikappstore.yaml` extension by convention.

## REST API for /app

```typescript
// List all /app entries (built-in + custom)
const apps = await fetch(`${base}/app`, auth).then(r => r.json());

// Each entry has: .id, name, yaml (raw YAML string), and metadata
// The 'yaml' field is a RouterOS string containing the full YAML document

// Add a custom /app from YAML text (fetch the file first)
await fetch(`${base}/app`, {
  method: "PUT",
  ...auth,
  body: JSON.stringify({ yaml: yamlText, "use-https": "no" }),
});
// The new app is disabled: PATCH it with {"disabled": "no"} (see Lifecycle)
```

**Note:** The `/app` endpoint requires the **container** extra package to be installed.

## Lifecycle on the Router

Measured on CHR 7.25.1 by tikoci/app-t3code[^t3code] unless another source is marked.

- **Before enabling:** `/app` refuses to enable an app until a disk is set with `/app/settings/set disk=<mount-point>`. Format it first (`/disk/format <id> file-system=ext4`; the id is positional).
- **Adding leaves the app disabled.** After `/app/add` or `PUT /rest/app`, run `/app/set [find where name=<app>] disabled=no`, then poll `/container` until the container is up. On 7.25.3, `/container/print` showed `running` for a container with no active check (`disable: true` or `test: ["NONE"]`; the images tested had no `HEALTHCHECK` of their own, and on a plain container an image's `HEALTHCHECK` runs when no command is set, so leaving out `healthcheck:` doesn't guarantee `running`), and `starting-with-healthcheck`, then `healthy` or `unhealthy`, for one with a check, which never shows `running`.[^lab-health] Over REST, `running` is the string `"true"`; the keys for the health states haven't been read, so REST-only automation that must know the service is healthy should probe the service itself (see `routeros-container`).
- **`use-https=yes` needs a hostname for the certificate**, the `/ip/cloud` name or your own domain. On a free-license CHR, which cannot get a cloud DNS name, the app stalled at `wait for reverse proxy` on 7.24.5 and was still there after 150 s on 7.25.1; use `use-https=no` in labs.[^ip-prefix][^chr-app]
- **Fetching YAML from a URL:** `/app/add yaml=([/tool/fetch url="https://…/my.tikapp.yaml" check-certificate=yes output=user as-value]->"data")`.
- **Never change an installed app's `yaml=` to change settings.** `/app/set … yaml=` recreates the app's volumes, wiping their data even for a comment-only change, and leaves the app disabled (7.25.1 and 7.26beta5). Back up every app-owned volume first if the YAML really must change.
- **Use `/app/update` for a new image and `/app/set environment=` for settings.** `environment=` restarts the container and keeps its volumes, and the value survived a reboot and an `/app/update` with an unchanged image (a real image change wasn't tested). It replaces the **whole** list; the YAML's `environment:` is only the starting value. A new value containing a comma is rejected from the CLI and REST because the list splits on commas (also on 7.26beta5). Rebuilding the list from `[/app/get <app> environment]` keeps comma values that came from the YAML.
- **Stop with `/app disable [find name=<app>]`** (and `/app enable`), not `/container/stop`: /app restarted a stopped container within about 30 s (RB5009 field report, 7.22+).[^ip-prefix]
- **A redeploy can change the container's IP and recreate its VETH** (RB5009 field report).[^ip-prefix] Point IP firewall rules at an address list and update its entry after a redeploy. Bridge-filter rules that named the old VETH turn invalid and are silently ignored, so isolation fails open: re-point them, or anchor them on the container that is redeployed least.
- **Check `/ip/reverse-proxy print` after deploying with `use-https=yes`.** RouterOS creates a reverse-proxy rule on the cloud hostname for the web port,[^manual-apps] which makes the app reachable through that name.

## JSON Schema for Validation

Two schema variants exist for each /app document:

| Schema | Purpose | Port validation | Env var names |
|---|---|---|---|
| `*.latest.json` | CI/strict validation | Regex patterns enforced | `^[A-Z_][A-Z0-9_]*$` only |
| `*.editor.json` | Editor/SchemaStore UX | No regex (allows autocompletion) | Case-insensitive |

The strict schema has regex `pattern` on port strings which **prevents VSCode autocompletion** — the YAML extension won't suggest values for fields with patterns. The editor variant removes these patterns.

### VSCode Integration

Add to VSCode settings for YAML autocompletion:

```json
{
  "yaml.schemas": {
    "https://tikoci.github.io/restraml/routeros-app-yaml-schema.latest.json": "*.tikapp.yaml",
    "https://tikoci.github.io/restraml/routeros-app-yaml-store-schema.latest.json": "*.tikappstore.yaml"
  }
}
```

Use `.editor.json` URLs for better autocompletion at the cost of less strict validation.

## Version History

- **7.22**: Initial /app support with basic service properties
- **7.23beta2**: New colon-style port format (`:label:tcp`)
- **7.26beta8**: Port ranges, `/udp` on a bare container port and long-syntax `protocol: udp` honored; stricter port parser
- **7.23+**: Additional service properties (`devices`, `expose`, `secrets`, `attach`)

## Common Mistakes

- **Assuming docker-compose compatibility** — not all properties are supported, some behave differently
- **Using `version:` key** — RouterOS ignores it; not needed
- **Mixing port format styles** in a single entry — each port string must use ONE style exclusively
- **An IP address in a port string** — on CHR 7.24.5 RouterOS published the first octet as the port; 7.26beta8 refuses the entry (see [Port Format](#port-format--two-styles))
- **Editing an installed app's YAML to change a setting** — it wipes the app's volumes; use `environment=` or `/app/update`
- **Secrets as literal `environment:` values** — custom-app YAML appears in `/export`; use `secrets:`
- **Uppercase env var names required** in strict validation — use `*.editor.json` for mixed case
- **Forgetting the container package** — `/app` returns 404 without the `container` extra package
- **Using `deploy:` or `resources:`** — not supported by RouterOS

## Additional Resources

- For RouterOS fundamentals, CLI syntax, REST API: see the `routeros-fundamentals` skill
- To try an app on a disposable CHR: the `routeros-tikoci-quickchr-cli` skill, "/app and containers on a CHR" (one `quickchr start` installs the container package, enables device-mode and attaches a blank disk to format for `/app`). Raw QEMU without quickchr: the `routeros-qemu-chr` skill
- MikroTik forum reference: <https://forum.mikrotik.com/t/amm0s-manual-for-custom-app-containers-7-22beta/268036/22>

[^manual-apps]: MikroTik manual, [Apps](https://manual.mikrotik.com/docs/containers/apps/) (as of 2026-11-20): "Map ports", "Runtime placeholders", "Secrets" and the `use-https` notes.
[^ports]: [#81](https://github.com/tikoci/routeros-skills/issues/81) and [tikoci/restraml#127](https://github.com/tikoci/restraml/pull/127): 58 port mappings sent through `/app/add` on CHR x86 7.24.7, 7.25.2, 7.26beta7 and 7.26beta8 (quickchr, container package), reading each app's `firewall-redirects`; on 7.26beta8 the dst-nat rules of an enabled app were checked too. Changelog: "app - add port range support in app YAML" (7.26beta8).
[^ip-prefix]: [#36](https://github.com/tikoci/routeros-skills/issues/36): CHR 7.24.5 x86 lab (container package, ext4 app disk) reproducing the field report from [adelomer12/routeros-inverterscout](https://github.com/adelomer12/routeros-inverterscout) (RB5009, 7.22+). The `dst-port=192` rule, the colon-style parse, the `use-https` stall and the missing `yaml-url` were seen on the CHR; the `/container/stop`, redeploy and `/export` items are from the field report (["Gotchas we hit"](https://github.com/adelomer12/routeros-inverterscout#gotchas-we-hit)).
[^t3code]: tikoci/app-t3code, [`AGENTS.md` "Gotchas"](https://github.com/tikoci/app-t3code/blob/037158bbf3c4776cf2be65b03e1d9a2536bceb67/AGENTS.md) and [`docs/research/2026-11-app-set-environment/README.md`](https://github.com/tikoci/app-t3code/blob/037158bbf3c4776cf2be65b03e1d9a2536bceb67/docs/research/2026-11-app-set-environment/README.md): disposable CHRs with an Alpine probe app that records volume recreation and restarts. All cases ran on 7.25.1 x86; 7.26beta5 repeated the append, comma-rejection and YAML-wipe cases.
[^chr-app]: [#37](https://github.com/tikoci/routeros-skills/issues/37): quickchr 0.6.0, CHR 7.25.1 x86 (2026-11-20). `/console/inspect` showed no `yaml-url` under `/app/add`; an app added without `use-https` defaulted to `yes` and still read `wait for reverse proxy` after 150 s, then ran within about 16 s of `use-https=no`. Log: `routeros-tikoci-quickchr-cli/references/cli-grounding.md` §"/app on CHR".
[^lab-health]: tikoci/app-t3code #7 lab, phase 2 (health checks), 7.25.3 x86 CHR: four throwaway `/app`s with different `healthcheck:`, `restart:` and `container_name:` keys, plus the container log of each restart. [README § Phase 2](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md#phase-2-health-checks-7253-x86-chr).
[^privileged]: tikoci/app-t3code #7, [measurements of 2026-11-24](https://github.com/tikoci/app-t3code/issues/7#issuecomment-7137563446) on x86 CHRs: `true`, `'true'`, `false`, `yes`, `maybe` and no key on 7.25.2 and 7.26beta7, `true` on 7.24.7, each read back from the resulting `/container` entry. The 7.25.3 [lab write-up](https://github.com/tikoci/app-t3code/blob/8e6bafd653ff1f25d89b6e841662a0de925941fe/docs/research/2026-12-routeros-container-lab/README.md) compared capabilities and `/dev` with `/container/add privileged=yes`, not through the YAML key.
