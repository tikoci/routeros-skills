# RouterOS /app YAML — Reference Examples

## Contents

- Minimal /app
- Full-Featured /app (All Properties)
- Store File (app-store-urls)
- Port Format Examples
- Placeholder Usage

## Minimal /app

```yaml
name: hello-nginx
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80/tcp"
```

## Full-Featured /app (All Properties)

This example shows every key the schema accepts, not what `/app` acts on.
On 7.25.3, `/app` ignored `container_name:` (the container was still
`app-<app name>`) and `restart:` (`restart-policy` stayed `no`); see the
property table in `SKILL.md`. Its health check is bounded with `curl -m`,
because RouterOS doesn't kill a check that times out, and it only shows
that nginx answers, not the backend behind it. With `user:` set, the
service listens above port 1024: a user other than root can't bind lower
ports in a RouterOS container unless the binary was given a file
capability (`cap_net_bind_service`, untested; see `routeros-container`).

```yaml
name: my-app
descr: A full-featured example app
page: https://example.com/my-app
category: productivity
icon: https://example.com/icon.png
default-credentials: admin:admin
url-path: /dashboard
auto-update: true

services:
  web:
    image: ghcr.io/owner/web-app:latest
    container_name: my-web
    hostname: web
    entrypoint: ["/bin/sh", "-c"]
    command: "nginx -g 'daemon off;'"
    ports:
      - "8080:8080:web:tcp"
      - "8443:8443/tcp:https"
      - target: 9090
        published: 9090
        protocol: tcp
        name: metrics
        app_protocol: http
    environment:
      APP_HOST: "[accessIP]"
      APP_PORT: "[accessPort]"
      DB_HOST: "[containerIP]"
      ROUTER_IP: "[routerIP]"
    volumes:
      - web-data:/var/www/html
    configs:
      - source: nginx-conf
        target: /etc/nginx/nginx.conf
        mode: 0644
    restart: unless-stopped
    depends_on:
      - db
    user: "1000:1000"
    healthcheck:
      test: ["CMD", "curl", "-f", "-m", "5", "http://localhost:8080/health"]
      interval: "30s"
      timeout: "10s"
      retries: 3
      start_period: "15s"
    shm_size: "256m"
    ulimits:
      nofile:
        soft: 65536
        hard: 65536

  db:
    image: postgres:16-alpine
    container_name: my-db
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: "[secret:db_password]"
    volumes:
      - db-data:/var/lib/postgresql/data
    restart: always
    expose:
      - "5432"
    stop_grace_period: "30s"

secrets:
  db_password:

volumes:
  web-data: {}
  db-data: {}

networks:
  app-net:
    name: my-network
    external: true

configs:
  nginx-conf:
    content: |
      worker_processes 1;
      events { worker_connections 1024; }
      http {
        server {
          listen 8080;
          # literal values: placeholder expansion in configs is unverified
          server_name app.example.lan;
          location = /health {
            # nginx liveness only; proxy it to the backend to check that too
            return 200 "ok";
          }
          location / {
            proxy_pass http://127.0.0.1:3000;
          }
        }
      }
```

## Store File (app-store-urls)

```yaml
# my-store.tikappstore.yaml
- name: app-one
  descr: First app in the store
  category: networking
  services:
    main:
      image: nginx:alpine
      ports:
        - "8080:80/tcp"

- name: app-two
  descr: Second app in the store
  category: monitoring
  services:
    grafana:
      image: grafana/grafana:latest
      ports:
        - "3000:3000/tcp:web"
      environment:
        GF_SECURITY_ADMIN_PASSWORD: "[secret:admin_password]"
      volumes:
        - grafana-data:/var/lib/grafana
  secrets:
    admin_password:
  volumes:
    grafana-data: {}
```

## Port Format Examples

Slash style (all RouterOS versions):

```yaml
ports:
  - "8080:80"                          # No protocol (defaults to tcp)
  - "8080:80/tcp"                      # Explicit tcp
  - "53:53/udp"                        # UDP
  - "8080:80/tcp:web"                  # With label
  - "53:53/udp:dns"                    # UDP with label
```

Colon style (7.23+):

```yaml
ports:
  - "8080:80:web:tcp"                  # Label then protocol
```

Use `/udp` for UDP: a trailing `:udp` (`"53:53:dns:udp"`) was accepted but mapped TCP on each build tested (7.24.7, 7.25.2, 7.26beta7, 7.26beta8; see SKILL.md, Port Format).

Ranges and bare container ports (7.26beta8+ for ranges and for `/udp` on a bare port):

```yaml
ports:
  - "8000-8010:8000-8010/udp:media"      # UDP range with a label
  - "8000-8010:9000-9010"              # Shifted range, same length
  - "8080"                             # Container port 8080 on host port 8080
```

Never put an address in front of the host port: on CHR 7.24.5 `"192.168.1.1:8080:80/tcp"` published port 192 ([#36](https://github.com/tikoci/routeros-skills/issues/36)), and 7.26beta8 refuses it (see SKILL.md, Port Format).

Long-form object syntax:

```yaml
ports:
  - target: 80
    published: 8080
    protocol: tcp
    name: web
    app_protocol: http
```

## Placeholder Usage

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80/tcp:web"
    environment:
      # Placeholders expand in environment values, not in port strings
      PUBLIC_URL: "[accessProto]://[accessIP]:[accessPort]"
      INTERNAL_IP: "[containerIP]"
      ROUTER: "[routerIP]"
```
