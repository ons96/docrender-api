# runbook (gap-tolerant ops)

Service: systemd user unit `docrender-api`, port 127.0.0.1:8091, auto-restart always, 350M cap.
Deploy/recover: `bash deploy/deploy.sh` (idempotent, safe after any offline gap).
Keys: `~/.secrets/docrender.env` (`DOCRENDER_API_KEYS=a,b`), chmod 600, never in repo.
Health: `curl localhost:8091/health`. Logs: `journalctl --user -u docrender-api -n 30`.
Update: push to main, re-run deploy.sh (git pull + restart). CI must be green first.
Offline behavior: caps enforced in sqlite, abuse auto-429s, no human step per order.
Support: async-only, 1-3 business days. Never promise faster.
## Public ingress (VPS-155)

1. Point a hostname at VPS-155 (a free `sslip.io` name works if you have no domain).
2. Copy `deploy/Caddyfile.example` to the VPS and run Caddy with `DOCRENDER_DOMAIN` set:
   `DOCRENDER_DOMAIN=api.example.sslip.io caddy run --config /etc/caddy/Caddyfile`
   (or add the same block to an existing Caddyfile).
3. Allow HTTP/HTTPS in the VPS firewall. Caddy handles TLS automatically.
4. Verify from outside: `curl https://$DOCRENDER_DOMAIN/health`.

Marketplace listing (RapidAPI or Lemon Squeezy) needs owner payout onboarding;
keys stay private and the service stays bound to 127.0.0.1:8091 behind Caddy.
