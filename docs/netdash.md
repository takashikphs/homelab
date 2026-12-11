# NetDash: a self-hosted homelab dashboard

One page for a home server: app shortcuts, device addresses, today's calendar, service health and disk space, in a retro terminal style that works on desktop and phone.

![NetDash with demo data](images/netdash.png)

*Screenshot uses made-up data.*

## Tech
- Node.js server with no framework; plain HTML, CSS and JavaScript
- Installable web app with a compact phone layout
- Docker Compose
- Tailscale for private remote access (HTTPS and a single-address subnet route)
- Google Calendar API through a read-only service account

## Access
```mermaid
flowchart LR
  P[Phone or tablet] -->|private tailnet, HTTPS| S[Home server]
  S --> N[NetDash]
  N --> A[Media server, recipes, wiki]
```

## Tailscale: private access without open ports
Tailscale builds an encrypted private network (a "tailnet") between your own devices. Each gets a private address and name that works from home or away, with no router port forwarding.

```mermaid
flowchart LR
  subgraph Tailnet["Private tailnet (own devices only)"]
    P[Phone]
    T[Tablet]
    S[Home server]
  end
  P -->|HTTPS| S
  T -->|HTTPS| S
  V[Public visitors] -->|Cloudflare tunnel| W[Public website only]
```

| Feature | Used for |
|---|---|
| Device names and addresses | Reaching the server by one name anywhere |
| Serve | HTTPS for the dashboard, and forwarding a few local-only apps |
| Subnet route (single address) | Reaching services that listen only on the home network address |
| Key expiry off (server only) | The server does not drop off the network while nobody is home |

Phones and tablets keep key expiry on, so a lost device ages out. Remove it from the account straight away too.

Tailscale is for the owner's devices. The tunnel is for the public.

## Agenda
```mermaid
flowchart LR
  C[Calendars shared view-only] --> SA[Service account] --> N[NetDash agenda]
```

## Monitoring
```mermaid
flowchart LR
  H[Scheduled heartbeat] --> M[Uptime service] --> T[Chat alert]
```

## Design choices
- **No public dashboard.** NetDash is reachable over the private network, not the internet. Only websites meant for visitors are published.
- **Read-only where possible.** The calendar account can view events and nothing else.
- **Secrets stay out of the code.** Settings live in an environment file and a secrets folder that are never committed.

## Lessons learned
- A Google OAuth app left in "Testing" expires refresh tokens after about a week. A service account suits an unattended dashboard better.
- A phone shortcut gets a clean web-app icon when the site is served over HTTPS.
- A service bound only to the LAN address is not reachable over the private network without a forward or subnet route.
