# Integral Proxy

```
browser ──► Scramjet UI + Wisp (:8080) ──► gluetun VPN tunnel ──► internet
                    │
                    └─ DNS: 1.1.1.1 / 1.0.0.1 (also through the tunnel)
```

- **Scramjet** (service worker) rewrites pages in the browser; requests go over a
  WebSocket to the **Wisp** server.
- Wisp resolves hostnames with `dns.resolve()` against **1.1.1.1 / 1.0.0.1**
  (set in `src/index.js`, override with `DNS_SERVERS`).
- The Wisp/Scramjet container uses `network_mode: service:vpn`, so it has no
  network of its own: all traffic, DNS included, exits through **gluetun**.
  Gluetun's kill switch blocks everything if the tunnel drops.
- Gluetun's own resolver is also Cloudflare, over DNS-over-TLS.

## Run

```bash
cp .env.example .env   # fill in your VPN credentials
docker compose up -d --build
```

Open http://localhost:8080.

Service workers need HTTPS on anything but `localhost`, so put it behind a
reverse proxy (Caddy, Nginx, Cloudflare Tunnel) with TLS if you host it remotely.

## Check it's working

```bash
docker exec vpn wget -qO- https://ipinfo.io/ip   # should be the VPN's IP
docker logs scramjet                              # shows "Wisp DNS servers: 1.1.1.1, 1.0.0.1"
```
Then visit `https://1.1.1.1/help` through the proxy: it shows whether you're
connected to 1.1.1.1.
