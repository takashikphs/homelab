# NetDash: a self-hosted homelab dashboard

One page for a home server: app shortcuts, device addresses, today's calendar, service health and disk space, in a retro terminal style that works on desktop and phone.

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
