# RouterOS `/system/license` REST API Reference

## Contents

- CHR License Tiers
- GET `/rest/system/license`
  - Free Tier (default)
  - Via `/rest/execute`
- POST `/rest/system/license/renew`
  - Request Fields
  - Response Shapes
- Error Classification
- Recommended Pattern

> Lab-verified on CHR 7.22.1 (x86_64). Every response shape below was captured via `curl` against a running instance.

Examples use two shell variables. Set them for your router first:

```sh
REST=http://192.168.88.1/rest   # http(s)://<router>[:<port>]/rest
AUTH='admin:<password>'         # user:password, sent as HTTP Basic
```

To keep a real password out of shell history, read it instead of typing it into the assignment: `IFS= read -rs PW && AUTH="admin:$PW"` (bash and zsh).

- **Service:** the [REST API](https://manual.mikrotik.com/docs/developer-guides/rest-api/) runs on the `/ip/service` `www` service (`http://`) and the `www-ssl` service (`https://`, which needs a certificate); the one you use must be enabled. Add `:<port>` when it is not on its scheme's default port (80 for `http`, 443 for `https`). Basic authentication sends the password with every request, so use `http://` only on an isolated network or inside an encrypted tunnel, and HTTPS everywhere else.
- **Hardware:** most [default configurations](https://manual.mikrotik.com/docs/getting-started/configuration-management/default-configurations/) put the router on `192.168.88.1`; the LTE CPE one uses `192.168.188.1`. Use the device's own credentials: later models ship with a [unique `admin` password](https://manual.mikrotik.com/docs/getting-started/configuration-management/default-configuration-passwords/) on the sticker, and earlier ones typically had none.
- **CHR:** CHR has no default configuration and no `192.168.88.1`. A stock CHR runs a DHCP client on `ether1` and logs in as `admin` with no password, so `AUTH=admin:` ([CHR first login](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/#first-login)); a cloud image can differ. For a quickchr CHR, `quickchr inspect <name> --json` gives both: `.services["rest-api"].url` for `REST` and `.services["rest-api"].auth.basic` for `AUTH` (see [routeros-tikoci-quickchr-cli](../../routeros-tikoci-quickchr-cli/SKILL.md)).

The service, hardware and CHR notes follow the MikroTik manual pages linked above, read in December 2026; they were not re-checked on a router.

## CHR License Tiers

| Level | Throughput Limit | Notes |
|-------|-----------------|-------|
| `free` | 1 Mbps per interface | Default for CHR |
| `p1` | 1 Gbps per interface | 60-day trial available via `/system/license/renew` |
| `p10` | 10 Gbps per interface | |
| `p-unlimited` | Unlimited | |

Trial upgrades to `p1` require valid MikroTik.com credentials and are limited per account.

## GET `/rest/system/license`

### Free Tier (default)

```json
{"level":"free","system-id":"7WwsTkLUKQG"}
```

Only two fields on a free CHR. No `expiration`, `nlevel`, or `deadline` keys exist.

After a trial upgrade, additional fields appear and `level` changes (e.g., to `"p1"`).

### Via `/rest/execute`

```json
{"ret":"  system-id: 7WwsTkLUKQG\r\n      level: free       "}
```

Standard RouterOS key-value text output with whitespace padding.

## POST `/rest/system/license/renew`

**Async command** — uses the `.section` array response pattern (same as `monitor-traffic`, `check-for-updates`). Blocks while contacting MikroTik license servers.

### Request Fields

| Field | Required | Description |
|-------|----------|-------------|
| `account` | Yes | MikroTik.com email address |
| `password` | Yes | MikroTik.com password |
| `level` | Yes | License level to request (e.g., `"p1"`) |
| `duration` | No | How long to wait for server response (RouterOS duration string: `"10s"`, `"15s"`) |

### Response Shapes

#### Missing credentials — HTTP 400

```bash
curl -u "$AUTH" "$REST/system/license/renew" \
  -X POST -H "Content-Type: application/json" \
  -d '{"level":"p1"}'
```

```json
{"detail":"missing =account=","error":400,"message":"Bad Request"}
```

Immediate response, no blocking.

#### Bad credentials — HTTP 200

```bash
curl -u "$AUTH" "$REST/system/license/renew" \
  -X POST -H "Content-Type: application/json" \
  -d '{"account":"user@example.com","password":"wrong","level":"p1","duration":"10s"}'
```

```json
[
  {".section":"0","status":"connecting"},
  {".section":"1","status":"renewing"},
  {".section":"2","status":"ERROR: Unauthorized"}
]
```

Takes ~2–5s to contact the server and receive the rejection.

#### Successful renewal — HTTP 200

```bash
curl -u "$AUTH" "$REST/system/license/renew" \
  -X POST -H "Content-Type: application/json" \
  -d '{"account":"valid@example.com","password":"correct","level":"p1","duration":"10s"}'
```

```json
[
  {".section":"0","status":"connecting"},
  {".section":"1","status":"done"}
]
```

After success, `GET /rest/system/license` reflects the new level.

#### Trial limit reached — HTTP 200

```json
[
  {".section":"0","status":"connecting"},
  {".section":"1","status":"renewing"},
  {".section":"2","status":"ERROR: Licensing Error: too many trial licences"}
]
```

#### Post-boot REST race (endpoint not initialized)

The response body contains system resource data instead of license data. This is the standard post-boot race condition — the endpoint has not finished initializing. Retry until the response matches the expected shape.

## Error Classification

All `.section` array responses arrive as **HTTP 200**, including errors. The `status` field in the final section entry determines success or failure:

| Last `status` value | Meaning | Action |
|---------------------|---------|--------|
| `"done"` | License accepted | Poll `GET /system/license` to verify level changed |
| `"connecting"` | Still in progress | Should not be final — indicates truncated response or missing `duration` |
| `"ERROR: Unauthorized"` | Bad MikroTik.com credentials | Throw immediately |
| `"ERROR: Licensing Error: too many trial licences"` | Account trial limit reached | Throw immediately |
| Any `"ERROR: ..."` | Server-side rejection | Throw immediately with the error text |

**Critical**: code MUST check the last section's `status` for an `"ERROR:"` prefix and throw immediately. Do NOT misclassify errors as "pending" and enter a polling loop — the error IS the final status.

## Recommended Pattern

```text
1. POST /rest/system/license/renew with duration="15s"
   Body: {"account":"...","password":"...","level":"p1","duration":"15s"}
2. Parse array response
3. Find the LAST entry (highest .section number)
4. Check its status field:
   - Starts with "ERROR:" → throw with the error message
   - Equals "done"        → poll GET /rest/system/license to verify level changed
5. If no credentials configured → skip renewal entirely (leave as free tier)
```
