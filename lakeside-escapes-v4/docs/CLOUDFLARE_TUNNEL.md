# Going live behind a Cloudflare Tunnel

A tunnel means the server dials OUT to Cloudflare. You open no inbound ports (no 80/443), there is no certificate to manage on the server, and the server's real IP stays hidden. Visitors reach `https://yourdomain` at Cloudflare, which passes them down the tunnel to the app container.

You still need a computer that is always on and has Docker: a VPS (any provider), or a spare machine at home. The tunnel replaces Caddy and port forwarding, not the server.

## Do I need Nginx?
No. `cloudflared` talks straight to the `app` container (Express already serves the site, the API and the photos, sets the security headers, and Cloudflare compresses responses at its edge). Adding Nginx would be one more thing to maintain for no gain. Add it only if you later want to serve something besides this one app.

## 1. Domain on Cloudflare
Add your domain to a free Cloudflare account and switch its nameservers at your registrar to the two Cloudflare gives you.

## 2. Create the tunnel
Zero Trust dashboard > Networks > Tunnels > Create a tunnel > Cloudflared > name it `lakeside`.
Copy the token (the long string after `--token`). You do not need to install anything it shows; Docker does that.
Under **Public hostnames** add:
- Hostname: `yourdomain.com` (and a second one for `www.yourdomain.com` if you want it)
- Service: `HTTP` and `app:4000`

Cloudflare creates the DNS records for you.

## 3. Start it on the server
```bash
git clone https://github.com/youngjackL/Lakeside-EscapesV3 /opt/lakeside && cd /opt/lakeside/deploy
cp .env.example .env && nano .env     # DOMAIN, TUNNEL_TOKEN, JWT_SECRET, ADMIN_TOKEN, MPESA_CALLBACK_SECRET, ...
docker compose -f docker-compose.tunnel.yml up -d --build
docker compose -f docker-compose.tunnel.yml ps      # app: healthy, cloudflared: running
```
Install Docker first (`curl -fsSL https://get.docker.com | sh`). Keep the firewall closed for everything except SSH.

## What the app already does for you
- **Real visitor IP.** `TRUST_PROXY` makes Express read `X-Forwarded-For/Proto`; `TRUST_CLOUDFLARE` makes it use Cloudflare's `CF-Connecting-IP` for rate limits and abuse checks. Only turn that on when no port is published, as in the tunnel compose file.
- **HTTPS detection.** Cloudflare sends `X-Forwarded-Proto: https`, which the app trusts, so secure links and M-Pesa callback URLs (`https://DOMAIN/api/mpesa/callback/...`) are right.
- **Start order.** `cloudflared` waits for the app's health check (`/api/health`). The app opens its SQLite file on start, so "database ready" and "app ready" are the same moment.
- **Cache headers.** Every `/api/*` response is `Cache-Control: no-store`. The built site files in `/assets` are cached for a year (their names change on each build). `index.html` is `no-cache`. `/uploads` photos are cached for 30 days (file names are random and never reused).

## Cloudflare cache rules (Caching > Cache Rules)
Cloudflare does not cache HTML or JSON by default, and the app marks them `no-store`, so the defaults are already safe. Optional extras, in this order:
1. **Bypass cache**: URI Path starts with `/api/` (availability, quotes, bookings, sessions, admin, M-Pesa callbacks, iCal feeds).
2. **Cache everything, Edge TTL 1 month**: URI Path starts with `/uploads/` or `/assets/`.
3. Everything else: leave as is.

Never cache `/api/availability`, `/api/quote`, `/api/bookings`, `/api/admin/*`, or `/api/mpesa/*`: a cached "free" calendar causes double bookings.

## M-Pesa callbacks
Safaricom's servers call `https://yourdomain/api/mpesa/callback/<MPESA_CALLBACK_SECRET>`. Keep it reachable:
- Do not put Cloudflare Access on it.
- Add a WAF custom rule: URI Path starts with `/api/mpesa/callback/` -> **Skip** (all remaining custom rules, Bot Fight Mode / Super Bot Fight Mode, rate limiting). Bot protection can block Safaricom and you will see payments succeed on the phone but never confirm on the site.
- Test with the Daraja sandbox before going to production.

## Protecting the admin area with Cloudflare Access
The admin screen is the page `#/admin`, but a "#" part is never sent to a server, so Access cannot protect the page itself. Protect what matters, the admin API:
1. Zero Trust > Access > Applications > Add > Self-hosted. Application domain: `yourdomain.com`, path `api/admin`.
2. Policy: Allow, Include **Emails** = your own email (login by one-time code).
3. Open `https://yourdomain.com/api/admin/summary` once in your browser and complete the Access login. After that, `https://yourdomain.com/#/admin` works from that browser, and your `ADMIN_TOKEN` is still required.
Anyone else is stopped at Cloudflare before their request reaches your server. Paid features are not needed (free plan covers 50 users).

## Updating
```bash
cd /opt/lakeside && git pull && cd deploy && docker compose -f docker-compose.tunnel.yml up -d --build
```
The `lakeside_data` volume (database, photos, backups) is kept. Back it up: run `docker compose -f docker-compose.tunnel.yml exec app node scripts/backup.js` on a schedule and copy `/data/backups` somewhere off the server.
