# secure-doc-drop

Originally published at https://www.timsalvador.com/blog/secure-doc-drop/

A reproducible setup for sending one sensitive file to one specific person without emailing it as an attachment and without handing anyone a password to manage. It puts the file in a private **Cloudflare R2** bucket behind a custom hostname gated by **Cloudflare Access**, authenticated with a **one-time PIN** Cloudflare emails straight to the recipient. Built entirely with Cloudflare's official [`cf`](https://developers.cloudflare.com/cf/) CLI, using an API token scoped to the minimum permissions the task actually needs.

> Built and validated on macOS with a Cloudflare account already running a domain's DNS. Generalizes to any domain on Cloudflare; the specific permission boundaries documented here are current as of `cf` 1.4.0 and may shift as Cloudflare's API evolves.

**📖 The full story, including every dead end and the permission boundaries that caused them, is at [timsalvador.com/blog/secure-doc-drop](https://www.timsalvador.com/blog/secure-doc-drop/) and in [docs/writeup.md](docs/writeup.md). The step-by-step operational runbook is in [howto.md](howto.md).**

---

## Results

| Check | Result |
|---|---|
| Public r2.dev bypass of the custom domain | Closed, confirmed `401` directly |
| Edge caching of the gated response | None (`no-store, no-cache, private, max-age=0`) |
| TLS floor | Enforced (TLS 1.1 hard-rejected) |
| HSTS | Missing (zone-wide tradeoff to close it) |
| OTP sent to an address not on the allow policy | Never (checked before dispatch) |
| Wrong-guess lockout on a single OTP | Confirmed, at or under 8 attempts |

---

## What's here

```
README.md          this file
LICENSE             MIT
howto.md            full build + security-testing runbook, step by step
docs/
  writeup.md         the blog post this repo is written up as
  images/            cover image for the post
```

---

## Quick start

```bash
git clone https://github.com/tim-salvador/secure-doc-drop.git
cd secure-doc-drop

# 1. Install Cloudflare's cf CLI
npm install -g cf@latest

# 2. Create a least-privilege API token (see howto.md for the exact permissions)
#    and export it, never commit it:
echo 'export CLOUDFLARE_API_TOKEN=...' > .env
echo 'export CLOUDFLARE_ACCOUNT_ID=...' >> .env

# 3. Follow howto.md: enable R2, create the bucket and custom domain,
#    add a One-Time PIN identity provider, create the Access policy and application.
```

---

## Design principles

- **Least privilege by construction.** The API token can create R2 buckets and Access apps/policies and edit DNS on one zone. It cannot read identity providers, billing, or audit logs; several build steps had to route around that deliberately rather than widen the grant.
- **No password, ever.** The recipient authenticates with a PIN Cloudflare emails to them. Nobody creates, holds, or transmits a shared secret at any point.
- **Verify, don't trust the config.** Every security claim in this repo (the r2.dev bypass being closed, the TLS floor, the OTP policy ordering) was confirmed with a live request, not just read off a dashboard setting.

---

## Requirements

- A domain already running as an active zone in a Cloudflare account.
- Node (for `cf` via npm) and `curl`.
- `age` (optional, only for client-side encryption on top of the Access gate, not required).

---

## Caveats, in brief

- **R2 needs a one-time manual toggle.** No API token can enable R2 on an account; that's a dashboard-only, human action, once per account.
- **The One-Time PIN identity provider is invisible to this token even after it exists.** Listing identity providers needs a broader permission this setup deliberately doesn't grant. Its ID has to come from the dashboard if you ever need it directly.
- **No per-path audit trail without an Enterprise plan.** The Access login log records the session-level auth event, not which specific file was requested afterward.
- **HSTS is off, and fixing it is zone-wide**, not scoped to just this one subdomain.

Full detail on all of these in the writeup.

---

## License

MIT. See [LICENSE](LICENSE).

## Author

Tim Salvador · [timsalvador.com](https://timsalvador.com) · [github.com/tim-salvador](https://github.com/tim-salvador) · [linkedin.com/in/tim-salvador](https://linkedin.com/in/tim-salvador)
