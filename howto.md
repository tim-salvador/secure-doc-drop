# Secure one-off document drop via Cloudflare R2 + Access (One-Time PIN)

Send a sensitive file (ID scan, SSN card, etc.) to one specific recipient without
emailing it as an attachment and without handing them a password to manage.
Built with Cloudflare R2 (storage) + Cloudflare Access (identity gate), driven
entirely by the `cf` CLI.

## Why this instead of emailing a scan or a password-protected zip

- A plain email attachment sits in plaintext on mail servers and in backups
  indefinitely.
- A password-protected archive still has the file sitting on those same
  servers, and someone has to invent, transmit, and manage a password out of
  band.
- This approach puts the file behind an identity check instead of a shared
  secret: Cloudflare itself emails a one-time code directly to the recipient's
  address. Nobody (including the sender) ever creates or holds a password.

## Architecture

```
recipient's browser
      |
      v
https://drop.<yourdomain>/<object-key>
      |
      v
Cloudflare Access  --- not authenticated --->  redirect to OTP login page
      |                                              |
      | authenticated                                | recipient enters email
      v                                              v
R2 bucket (private, custom domain)  <---------  Cloudflare emails a 6-digit code
      |                                              |
      v                                              v
file served over HTTPS                        recipient enters code, is let through
```

Cloudflare Access sits in front of the hostname at the edge. An unauthenticated
request never reaches R2 at all — it's redirected straight to a login
challenge. There's no Worker and no reverse proxy in the middle; R2's native
custom-domain support is what lets Access gate it directly.

## Dependencies

- A domain already running as an active zone in your Cloudflare account
  (DNS-managed there, not just added).
- Cloudflare's official CLI, [`cf`](https://developers.cloudflare.com/cf/)
  (not `wrangler` — wrangler is Workers-only and can't touch Access or manage
  R2 custom domains the way `cf` does):
  ```bash
  npm install -g cf@latest
  ```
- R2 enabled on the account once, by hand, in the dashboard (**R2 Object
  Storage** → enable). This is a one-time account action; it can't be done via
  API/token, and it typically requires accepting R2's terms and having a
  payment method on file even though normal single-file use stays inside the
  free tier.
- A Cloudflare Zero Trust org already provisioned on the account (true by
  default once you've opened the Zero Trust dashboard at least once).
- A **One-Time PIN** identity provider added once, by hand, in the dashboard:
  **Zero Trust → Integrations → Identity providers → Add new identity
  provider → One-time PIN**. Not on by default.
- `age` (optional, only if you want to encrypt the file client-side on top of
  the Access gate): `brew install age`.

## The API token: least privilege

Cloudflare tokens only support scoped permissions (no legacy global key).
Create one **custom token** with exactly two policies:

**Account policy** — scope: entire account (Access/Zero Trust permissions
have no finer-grained scope than account-wide):
- `Workers R2 Storage: Edit`
- `Access: Apps and Policies: Edit`

**Zone policy** — scope: the specific zone only (e.g. `<yourdomain>`, not
"All zones"):
- `Zone: Read` (lets the CLI resolve the zone by name)
- `DNS: Edit` (creates the CNAME the custom domain needs)

Deliberately **not** granted, and why it matters:

- `Account Settings: Read` — not needed. The account ID isn't a secret; just
  read it from the dashboard and export it yourself rather than granting a
  scope for convenience.
- `Access: Organizations, Identity Providers, and Groups` (any level) — this
  is what manages identity providers themselves. It's wider than anything a
  one-off file transfer needs, so the OTP identity provider gets added once by
  hand in the dashboard (see Dependencies) instead of via API. Two concrete
  consequences of not having this permission, encountered while building this:
  - `cf zero-trust identity-providers list` returns an empty list even after
    the OTP provider exists — it's not visible to a token that lacks this
    scope. The provider's ID has to be read from its dashboard URL if you ever
    need it directly (the edit link for the row in **Identity providers**
    contains its UUID).
  - Referencing that IdP ID explicitly in an Access application's
    `allowed_idps` field fails with `access.api.error.invalid_request:
    allowed_idps is invalid` — the API won't let a token attach a resource it
    can't itself see. **Workaround:** omit `allowed_idps` entirely. Per
    Cloudflare's docs, omitting it means "all configured identity providers
    are allowed" — and since OTP is the *only* IdP on the account, that has
    the identical practical effect with zero extra permission. The one cost:
    `auto_redirect_to_identity` (skip-straight-to-OTP) requires exactly one
    explicit IdP in `allowed_idps`, so without it the recipient sees Access's
    standard login page (one button) instead of being redirected instantly —
    a cosmetic difference only.
  - The same boundary also blocks `cf zero-trust access logs
    access-requests list` (403 Authentication error) and `cf zero-trust
    organization get` (403). Check the Access login log in the dashboard
    instead (**Zero Trust → Logs → Access**) — that's a read action that
    needs no token at all.

Set a short **TTL** on the token (days, not months) since this is a one-off
project, not standing infrastructure.

Store the token and account ID in a local `.env` (gitignored — see below),
never in chat, never committed:

```
export CLOUDFLARE_API_TOKEN=<token>
export CLOUDFLARE_ACCOUNT_ID=<account id>
```

Every command below assumes `set -a && source .env && set +a` has been run
first in the same shell.

`.gitignore` for this project:
```
.env
.env.*
*.age
secrets/
```

## Verify the token before building anything

```bash
cf user tokens verify
```
(Not `cf auth whoami` — a known bug reports valid scoped tokens as invalid
there. `cf user tokens verify` hits `/user/tokens/verify` directly and is
accurate.)

Then exercise each granted scope read-only, one at a time, before creating
anything:

```bash
cf r2 buckets list                            # tests Workers R2 Storage
cf zones list --name <yourdomain>             # tests Zone: Read
cf zero-trust access applications list        # tests Access: Apps and Policies
```

`cf r2 buckets list` will fail with `"Please enable R2 through the Cloudflare
Dashboard"` (code 10042) until the one-time R2 enablement step above is done —
that's an account-state error, not a permissions bug.

## Build steps

**1. Create the bucket**
```bash
cf r2 buckets create --name secure-doc-drop
```

**2. Attach the custom domain** (get the zone ID from the `cf zones list` call
above):
```bash
cf r2 buckets domains custom create secure-doc-drop \
  --domain drop.<yourdomain> \
  --zone-id <zone-id-from-cf-zones-list> \
  --min-tls 1.2 \
  --enabled true
```
Check provisioning status (`ssl`/`ownership` both need to show `active`,
usually within a few minutes):
```bash
cf r2 buckets domains custom get drop.<yourdomain> --bucket-name secure-doc-drop
```

**3. Create a reusable Access policy** scoped to one recipient email:
```bash
cf zero-trust access policies create --body '{
  "name": "secure-doc-drop allow recipient",
  "decision": "allow",
  "include": [{ "email": { "email": "<recipient>@<theirdomain>" } }]
}'
```
Note the returned `id` field in the response — that's the value every
`<policy-id-from-step-3>` placeholder below refers to.

**4. Create the Access application**, pointed at the hostname, referencing
that policy, with no `allowed_idps` (see permissions section above for why):
```bash
cf zero-trust access applications create --body '{
  "name": "secure-doc-drop",
  "type": "self_hosted",
  "destinations": [{ "type": "public", "uri": "drop.<yourdomain>" }],
  "policies": [{ "id": "<policy-id-from-step-3>", "precedence": 1 }],
  "session_duration": "30m",
  "app_launcher_visible": false
}'
```

**5. Confirm the gate is live** before uploading anything real:
```bash
curl -sS -D - -o /dev/null "https://drop.<yourdomain>/"
```
Expect `HTTP/2 302` redirecting to
`https://<your-team>.cloudflareaccess.com/cdn-cgi/access/login/...` — an
unauthenticated request must never see file content.

**6. Dry run with a harmless test file and your own email first.** Only move
to the real document after a full OTP round-trip (request code, receive it,
enter it, retrieve the file) succeeds.
```bash
cf r2 objects put test.txt --bucket-name secure-doc-drop \
  --file ./test.txt --content-type text/plain
```
Then visit `https://drop.<yourdomain>/test.txt` in an incognito window.

## Lesson learned during the dry run: OTP deliverability is address-dependent

The first test, against a personal address on a different domain, never
arrived — not in spam, not anywhere, and it never showed up in Cloudflare's
Access log either, meaning the mail simply didn't land. A second test against
an address on a domain already running through Cloudflare worked
immediately, full round trip.

Takeaway: **test OTP delivery to the exact recipient domain you'll actually
use before relying on this for the real transfer.** Some mail providers
silently reject or drop first-contact mail from an unfamiliar sending
infrastructure; Cloudflare's dashboard will show the code as "sent" from its
side even when the receiving server never accepts it. If a real recipient's
domain blocks it, there's no workaround from this side except warning them in
advance to check spam/quarantine, or falling back to one of the other options
(the E-Verify remote procedure, Signal, etc.) for that specific recipient.

## Testing the security of this setup

Verify these before trusting the setup with a real document — most are a
single `curl` call.

**1. The R2 public dev URL must not bypass Access.** Every R2 bucket gets a
`pub-<hash>.r2.dev` managed domain in addition to any custom domain. Access is
attached to the *custom domain hostname*, not the bucket itself — if the
r2.dev domain is left enabled, it serves the same objects with zero
authentication, completely undermining everything else here. Check it's
disabled, then confirm directly rather than trusting the flag:
```bash
cf r2 buckets domains managed get secure-doc-drop   # expect "enabled": false
curl -sS -D - -o /dev/null "https://pub-<hash>.r2.dev/<object-key>"  # expect 401
```

**2. The gated response must never be cached.**
```bash
curl -sS -D - -o /dev/null "https://drop.<yourdomain>/<object-key>" | grep -i cache-control
```
Expect `private, max-age=0, no-store, no-cache, must-revalidate` on every
request — if Cloudflare's edge ever cached this response, one authenticated
fetch could leak to later unauthenticated visitors.

**3. The TLS floor must be enforced, not just configured.**
```bash
curl -sS --tls-max 1.1 -D - -o /dev/null "https://drop.<yourdomain>/<object-key>"
```
Expect a hard protocol-level failure (`tlsv1 alert protocol version`), not a
successful connection.

**4. HTTP must redirect to HTTPS.**
```bash
curl -sS -D - -o /dev/null "http://drop.<yourdomain>/<object-key>"   # expect 301 to https://
```
Note: a redirect alone doesn't fully close the gap — without an HSTS header,
an active network attacker could still intercept the very first plaintext
request before the redirect happens. Check for
`strict-transport-security` in the response headers. If it's missing,
enabling HSTS closes this, but it's a **zone-wide** setting (affects every
subdomain on the zone, not just this one) — weigh that before turning it on
for a short-lived one-off project.

**5. Access must check the policy *before* sending the OTP, not after.**
This is the core security property of the whole design, and it's easy to
get backwards (an earlier draft of this doc did). Per Cloudflare's docs:
Cloudflare only sends the OTP email if the submitted address is allowed by
the Access policy. Blocked addresses never receive a code — and by design,
the login page always claims "a code has been emailed to you" regardless, so
the response can't be used to enumerate which addresses are permitted. To
verify this directly: submit an email that is **not** in the policy's
include list and confirm no email arrives. (If you ever see the opposite —
an arbitrary email receiving a working code that lets it reach the file —
something is badly misconfigured.)

**6. Confirm blocked attempts actually show up in the audit trail.**
Zero Trust → Insights → Logs → **Access authentication logs** (not the
plain Access log view) records every login attempt, allowed or blocked —
filter by the email you just tested to see the decision. This needs
`Access: Audit Logs Read` on the token to pull via `cf`, which this setup
deliberately doesn't grant; check it in the dashboard instead.

**7. OTP brute-force resistance — confirmed behavior, and what's still open.**
Request a code, then deliberately enter one wrong 6-digit guess.

Confirmed: a wrong guess fails immediately and bounces to the email-entry
screen rather than offering a retry loop on that same page. The failure
message is also deliberately generic (the same "doesn't have access"-style
wording covers both "wrong code" and "right code but the policy denies
you"), so the response alone can't tell an attacker which case they hit.

Not as strong as it first looks, though: resubmitting the same allowed
email afterward does **not** necessarily send a fresh code — it can simply
redisplay the code-entry screen while the originally issued PIN is still
live, and that original PIN still works. So "bounced back to email" is a UI
detour, not proof the code died. The only hard limit directly confirmed is
the 10-minute total validity window.

**Resolved by testing:** yes, there is a real server-side attempt cap.
Eight wrong guesses in a row against the same PIN (via the resubmit-email
detour from above) was enough to invalidate it entirely — the previously
correct code stopped working too, meaning the whole PIN got locked out, not
just the individual bad guesses rejected one-by-one forever. The exact
threshold between 1 and 8 wasn't pinned down (not worth scripting further
attempts against a live endpoint to find the precise number — that's the
kind of probing that can trip Cloudflare's own abuse detection on the
account), but the control itself is confirmed present, which is what
mattered.

Recovering from a locked-out PIN is simple and not a real lockout of the
identity, but it isn't instant either: immediately resubmitting the email or
reloading the login URL right after lockout did **not** issue a new code —
there's a cooldown period before a fresh PIN can be requested again. After
waiting, a resend did go through. The exact cooldown duration wasn't
measured (not worth timing precisely against a live endpoint), but its
existence is confirmed. This is a second, independent layer on top of the
per-PIN attempt cap: it also slows down an attacker cycling through fresh
PINs as fast as they exhaust each one, rather than only limiting guesses
within a single PIN's lifetime.

**8. Session expiry.** Log in, then wait past the configured
`session_duration` (30 minutes here) and confirm the application actually
re-prompts for login rather than silently extending the session.

**9. OTP deliverability troubleshooting, if it ever recurs:** Cloudflare
sends OTP mail from `noreply@notify.cloudflare.com` (domain
`notify.cloudflare.com`, IP range `104.30.16.2`-`104.30.16.7`). If a
recipient's mail gateway is filtering it, allowlisting that sender is the
concrete fix — worth doing in advance for the real recipient's domain if you
have any ability to affect their mail filtering, rather than only warning
them to check spam after the fact.

## Using it for real

**1. Point the policy at the actual recipient.** Use the same policy ID
noted when you created it in step 3 of the build steps above (or look it up
again any time with `cf zero-trust access policies list`):
```bash
cf zero-trust access policies update <policy-id-from-step-3> --body '{
  "name": "secure-doc-drop allow recipient",
  "decision": "allow",
  "include": [{ "email": { "email": "<real-recipient>@<recipient-domain>" } }]
}'
```

**2. (Optional) encrypt the file at rest.** Given Access already gates
identity over HTTPS, this is defense-in-depth against a future misconfig, not
a required layer — and a passphrase here just reintroduces the "relay a
secret to a non-technical person" problem this whole setup avoids. If used
anyway, skip a passphrase; there's no clean recipient-side key to encrypt to
in this scenario.

**3. Upload the real file:**
```bash
cf r2 objects put <filename> --bucket-name secure-doc-drop \
  --file <path> --content-type <mime-type>
```

**4. Send the recipient the plain link** (`https://drop.<yourdomain>/<filename>`)
through whatever channel you already use with them (email is fine for the
*link* — it's useless without the OTP tied to their own inbox). Give them a
heads-up in advance that they'll see a Cloudflare login page and an emailed
code, and to check spam, since it's an unfamiliar sender to their mail
system.

**5. Confirm receipt** via **Zero Trust → Logs → Access** in the dashboard
(the token intentionally can't read this log — see permissions section), not
just by taking the recipient's word for it.

**6. Delete the object immediately after confirmed receipt:**
```bash
cf r2 objects delete <filename> --bucket-name secure-doc-drop --force
```

**7. Tear down when done** (optional, but tidy): delete the Access
application and policy, remove the custom domain, delete the bucket, and
either let the API token expire on its own short TTL or revoke it early in
the dashboard.
