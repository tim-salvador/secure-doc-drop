---
tags: [cloudflare, security, zero-trust, r2]
---

# Sending Documents with PII Through Cloudflare R2 and Access

*I needed to send a sensitive document without emailing or handing anyone a password. I built a one-time document drop on Cloudflare R2, Access gated by a one-time PIN, and broke it on purpose a few times before trusting it with anything real.*

---

![Browser window showing a one-time-PIN verification screen: "Enter your code," a note that a code was emailed and expires in 10 minutes, a six-digit code field, and a Verify button](images/cover.jpg)

Every now and then I'm faced with the challenge that company X needs some sensitive files: a driver's license photo, tax documents, secret keys, yet they don't offer a secure means to receive them. The obvious way often suggested is to attach them to an email. We all know this is a no-no. A mail server's job is to keep a permanent copy of everything that passes through it, including attachments, replicated into every backup downstream. A password-protected zip doesn't fix that, it just adds a second secret that someone still has to invent, transmit, and that a non-technical recipient now has to manage. I used my Cloudflare account to build the alternative myself: one file, served from a private bucket, gated by an identity check instead of a shared secret. This is the full build, including the two places it quietly broke before I trusted it with anything real: a CLI that wanted far more account access than the job needed, and an OTP flow that reported success while silently refusing to send.

---

## TL;DR

The subject is a file transfer alternative to exactly one recipient, once. Email fails on the oldest reason in security: permanence you didn't ask for. The path that works is a private Cloudflare R2 bucket behind a custom hostname, with Cloudflare Access sitting in front of that hostname and gating it with a one-time PIN emailed straight to the recipient's own inbox. Nobody, including me, ever creates, holds, or relays a password. The entire pipeline (bucket, custom domain, Access application, Access policy) is scriptable end to end with Cloudflare's `cf` CLI.

| Check | Result |
|---|---|
| Public r2.dev bypass of the custom domain | Closed, confirmed `401` directly, not just trusted from config |
| Edge caching of the gated response | None (`no-store, no-cache, private, max-age=0`) |
| TLS floor | Enforced (TLS 1.1 hard-rejected at the protocol level) |
| HSTS | Missing. A real gap, and a zone-wide tradeoff to close it |
| OTP sent to an address not on the allow policy | Never. Checked before dispatch, not after |
| Wrong-guess lockout on a single OTP | Confirmed, somewhere at or under 8 attempts |

This writeup is both the story, detours included, and a runbook. The companion repo has the full command reference.

---

## The setup

- **Target:** Cloudflare R2 (object storage) and Cloudflare Zero Trust Access (the identity gate), built with `cf`, Cloudflare's CLI that reached 1.0 shortly before this build and replaced Wrangler's narrower, Workers-only command set with one that covers the full account API: R2, DNS, and Access all in one tool.
- **Goal:** send a file to one recipient, once, without email or a shared password.
- **Constraints:** CLI-first and reproducible (every step had to be a command that belongs in a runbook), least-privilege by construction (the API token should be able to do exactly this job and nothing else), and cheap (no reason a one-time transfer should leave the free tier).

The least-privilege constraint mattered more than usual here because the token itself would be making changes directly against the account, not just reading from it. Every scope it carried had to be narrowed to exactly what the job needed.

---

## Act 1: The CLI that wanted my billing permissions

The obvious first move was `npx wrangler login`. It opened a browser consent screen requesting, among other things: `workers:write`, `d1:write`, `pages:write`, `ssl_certs:write`, `ai-search:write`, `queues:write`, `secrets_store:write`, `containers:write`, `cloudchamber:write`, `email_sending:write`, and `billing:write`. That's the entire Workers platform surface area, requested for a task that needed exactly three things: create an R2 bucket, add a DNS record, and configure an Access policy. Granting a local OAuth token that can touch billing, for a job that is "upload some files," is a lot of blast radius for very little benefit.

Reading the consent screen before clicking it is the only reason this got caught. The login attempt was left to time out unapproved, and I went looking for a narrower tool instead:

```
Attempting to login via OAuth...
Opening a link in your default browser: https://dash.cloudflare.com/oauth2/auth?...
  scope=k2.read%20k2.write%20account:read%20user:read%20workers:write%20...
  %20billing:write%20offline_access
```

Cloudflare had, as it turned out, just shipped a replacement: `cf`, a CLI generated from their public API (over 2,900 commands, versus Wrangler's roughly 280, Workers-only) and explicitly designed around scoped API tokens rather than broad logins. It doesn't support the legacy global API key at all, scoped tokens only, and reads `CLOUDFLARE_API_TOKEN` from the environment ahead of any saved login profile. That's the tool this entire build ended up using.

**Lesson #1:** A CLI's default login flow asks for every scope it might ever need across its entire feature surface, not the scope your specific task needs. Read the consent screen before approving anything.

---

## Act 2: A token that can only do three things

With `cf` installed, the actual token: one custom Cloudflare API token, two policies.

Account-scoped (Access and Zero Trust permissions don't support anything finer than account-wide):
- `Workers R2 Storage: Edit`
- `Access: Apps and Policies: Edit`

Zone-scoped, restricted to the one domain in play, not "All zones":
- `Zone: Read`
- `DNS: Edit`

The first pass at this got two things wrong: the zone policy targeted the wrong domain entirely (a leftover from a different project in the same Cloudflare account), and it carried six zone-level permissions instead of two, including `Zone: Edit`, which covers zone settings, SSL configuration, and the ability to pause the zone, none of which a single CNAME record needs. Fixing it took correcting the zone target and trimming `DNS Settings`, `Zone`, `Zone Custom Assets`, `Zone Settings`, and `Zone Versioning` down to just `Zone: Read` and `DNS: Edit`.

Deliberately not granted, and this is the permission that caused the most friction later: `Access: Organizations, Identity Providers, and Groups`, the permission group that manages identity providers themselves. More on that in Act 5.

Before building anything, every granted scope got exercised read-only, one call at a time:

```
=== R2 buckets (tests Workers R2 Storage:Edit) ===
{"error":{"kind":"api","message":"Please enable R2 through the Cloudflare Dashboard.",
"status":403,"errors":[{"code":10042,"message":"Please enable R2 through the Cloudflare Dashboard."}]}}

=== Zone lookup (tests Zone:Read) ===
result_info: {"page":1,"per_page":20,"total_pages":1,"count":1,"total_count":1}
[{ "id": "...", "name": "<my domain>", "status": "active", ... }]
```

The zone check passed clean. The R2 check failed, but not because of a permission mistake.

**Lesson #2:** Scope a token to resource type and action, not to "whatever the dashboard's console happens to offer in that section." Then prove each granted permission does what you think, read-only, one call at a time, before creating anything. The R2 failure above looked identical to a permissions bug and wasn't one, which is exactly why testing instead of assuming matters.

---

## Act 3: R2's one-time toll booth

`cf r2 buckets list` kept returning `"Please enable R2 through the Cloudflare Dashboard"` (error code `10042`) no matter how the token was scoped. R2 has an account-level switch, separate from any API permission, that has to be flipped once by hand in the dashboard, typically requiring acceptance of R2's terms and a payment method on file even though ordinary single-file use never leaves the free tier. No API token, however permissioned, can flip that switch. After enabling it manually:

```
result_info: {"total_count":0}
{"buckets": []}
```

**Lesson #3:** Some Cloudflare products gate on an account-level toggle that sits entirely outside the API token's reach. A least-privilege token can still get stuck behind a one-time manual step; budget for it rather than assuming every 403 is a scope problem.

---

## Act 4: Building the pipe

With R2 live, the rest was mechanical: create the bucket, attach a custom domain to it (this is the part that lets Access gate the bucket directly, with no Worker or reverse proxy in between), create a reusable Access policy scoped to one recipient email, and create the Access application that ties the hostname to that policy.

```
$ cf r2 buckets create --name secure-doc-drop
{
  "name": "secure-doc-drop",
  "creation_date": "2026-12-29T12:22:13.279Z",
  "location": "ENAM",
  "storage_class": "Standard"
}
```

```
$ cf r2 buckets domains custom create secure-doc-drop \
    --domain drop.<my domain> --zone-id <zone-id> --min-tls 1.2 --enabled true
{
  "domain": "drop.<my domain>",
  "minTLS": "1.2",
  "enabled": true
}
```

Checking provisioning status a moment later confirmed both the certificate and the DNS ownership check had gone live:

```
{
  "domain": "drop.<my domain>",
  "status": { "ssl": "active", "ownership": "active" }
}
```

---

## Act 5: The permission wall Access put up on itself

The architecture calls for a one-time PIN as the login method, but a fresh Zero Trust org doesn't have one configured by default; it has to be added once, by hand, under Identity providers. That part is unavoidable and fine. What wasn't fine: the token I'd deliberately scoped without `Access: Organizations, Identity Providers, and Groups` also could not *see* the identity provider once it existed.

```
$ cf zero-trust identity-providers list
result_info: {"page":1,"per_page":200,"count":0,"total_count":0,"total_pages":0}
[]
```

Empty, even after the provider was created and visible in the dashboard. Reading its UUID out of the dashboard's own edit-link URL and wiring it explicitly into the Access application's `allowed_idps` field made things worse, not better:

```
{"error":{"kind":"api","message":"access.api.error.invalid_request: allowed_idps is invalid,
check the provided IdP id(s) are valid","status":400}}
```

The API refuses to let a token attach a resource reference it can't itself read, which is the correct behavior, just not the one I expected. The fix was to stop trying to name the identity provider at all. Cloudflare's own docs for this field: if you omit `allowed_idps`, every configured identity provider is allowed. Since the one-time PIN was the *only* identity provider on the account, "all of them" and "the one I wanted" were the same set:

```json
{
  "name": "secure-doc-drop",
  "type": "self_hosted",
  "destinations": [{ "type": "public", "uri": "drop.<my domain>" }],
  "policies": [{ "id": "<policy-id>", "precedence": 1 }],
  "session_duration": "30m",
  "app_launcher_visible": false
}
```

This created cleanly. The only cost: `auto_redirect_to_identity` (skip straight to the OTP screen) requires exactly one explicit entry in `allowed_idps`, so without it the recipient sees Access's generic login page with one button instead of landing on the OTP prompt directly. A cosmetic difference, not a security one.

**Lesson #4:** A token can't wire in a reference to a resource it can't itself see, and that's the system working as intended, not a bug to route around with more permissions. When least privilege collides with a required field, check whether the field has a default that happens to match your intent before widening the grant. Here, the implicit default ("all identity providers") and the explicit list ("the one identity provider") resolved to the identical outcome, for free.

---

## Act 6: The dry run that lied

With the application live, a `curl` against the bare hostname confirmed the gate itself: an unauthenticated request never reaches R2 at all.

```
HTTP/2 302
location: https://<team>.cloudflareaccess.com/cdn-cgi/access/login/drop.<my domain>?...
```

Then the first real test: a harmless text file, and my own email address, on a personal domain unrelated to the one this whole project lives on. No code ever arrived. Not in spam, not anywhere, and Cloudflare's own Access login log showed no record of the attempt at all.

The honest explanation took a docs search to find, and it directly contradicts what I'd assumed and said out loud earlier in the build: I'd claimed Access issues the OTP to any email address and only checks the policy afterward, to decide allow or deny. That's backwards. Per Cloudflare's own documentation on the one-time PIN flow:

> Cloudflare only sends the email if the user is allowed by an Access policy... By design, blocked users will not receive an email. The login page will always say "A code has been emailed to you," regardless of whether or not an email was actually sent.

The policy check happens *before* dispatch, not after, specifically so the response can't be used to enumerate which addresses are valid. A second test, against an address on a domain already running through Cloudflare, worked on the first try, full round trip. The difference wasn't a bug in either case; one address was never going to receive anything because the login UI lies by design about having sent it, which is good security and a confusing debugging experience at the same time.

If the real recipient's mail provider turns out to be the kind that silently filters an unfamiliar sender, the concrete fix is allowlisting the actual sending infrastructure, not the one I'd have guessed: `notify.cloudflare.com`, sender `noreply@notify.cloudflare.com`. I'd drafted recipient-facing instructions naming `noreply@cloudflare.com` before catching this; telling someone the wrong sender address to expect is its own small failure mode, since a mismatch between what you promised and what shows up is exactly the kind of thing that reads as a phishing red flag to a careful person.

**Lesson #5:** "The login page says it sent a code" is not evidence that a code was sent. For OTP delivery specifically, the policy gate sits in front of the send, not behind it, and the UI is deliberately uninformative about which case you hit. Test delivery against the real recipient's mail domain ahead of time, and if you're pre-briefing a non-technical recipient on what to expect in their inbox, verify the sender address against documentation instead of a plausible guess.

---

## Act 7: Trying to break my own lock

Before trusting this with the real files, every claim about its security got tested rather than assumed.

**The public r2.dev bypass.** Every R2 bucket gets a managed `pub-<hash>.r2.dev` domain alongside any custom domain, and Access is attached to the custom hostname, not the bucket itself. If that managed domain were left public, it would serve the same objects with no authentication at all, which would make everything else here theater.

```
$ cf r2 buckets domains managed get secure-doc-drop
{ "enabled": false, "domain": "pub-<hash>.r2.dev" }

$ curl -sS -D - -o /dev/null "https://pub-<hash>.r2.dev/test.txt"
HTTP/1.1 401 Unauthorized
```

Disabled in config, and confirmed refusing the request directly rather than trusted on the flag's word.

**Caching and transport.** The Access-gated response carried `no-store, no-cache, private, max-age=0` on every request, meaning an authenticated fetch couldn't leak to a later unauthenticated visitor through Cloudflare's own edge cache. Capping the client at TLS 1.1 against a domain configured for a 1.2 floor produced a hard protocol-level rejection, not a successful connection. HTTP requests redirected to HTTPS, but there was no `Strict-Transport-Security` header, meaning an active network attacker could still attempt to intercept the very first plaintext request before that redirect fires. Closing that gap means enabling HSTS, which is a zone-wide setting affecting every subdomain on the domain, not just this one, a real tradeoff I left open rather than flip casually for a short-lived project.

**OTP guessing.** Entering a deliberately wrong six-digit code failed immediately and bounced back to the email-entry screen rather than offering another try on the same code. The failure message is also generic by design (the same wording covers "wrong code" and "right code but the policy denies you"), so the response alone can't tell an attacker which case they hit. My first read of this was that the code had died outright; it hadn't. Resubmitting the same email afterward didn't send a new code, it just redisplayed the entry screen while the original PIN was still live and still worked. The real limit only showed up after eight wrong guesses in a row against that one PIN: the correct code stopped working too, and requesting a fresh one immediately afterward was refused until a cooldown passed.

**Lesson #6:** Don't assert a security property from documented behavior or from how a UI happens to look. The gap between "it bounced me back to the email screen" and "that code is actually dead" was real, and the only way to find it was testing the live app with a disposable address, not reading about it.

---

## The architecture

```
recipient's browser
        |
        v
https://drop.<mydomain>/<file>
        |
        v
  Cloudflare Access ---not authenticated---> redirect to OTP login
        |                                           |
        | authenticated                             | recipient enters email
        v                                           v
  R2 bucket (private,                      Cloudflare checks the policy,
  custom domain)  <-----------------        then emails a 6-digit code
        |                                           |
        v                                           v
  file served over HTTPS              recipient enters code, is let through
```

No Worker, no reverse proxy. R2's native custom-domain support is what lets Access sit directly in front of the bucket.

---

## Results, and honest tradeoffs

### Security checks, confirmed rather than assumed

| Check | Method | Result |
|---|---|---|
| r2.dev bypass | Direct `curl` to the managed domain | `401`, closed |
| Edge caching | `cache-control` header on two consecutive requests | `no-store`, never cached |
| TLS floor | `curl --tls-max 1.1` against a 1.2-floor domain | Hard protocol rejection |
| HTTP downgrade | Plain `http://` request | `301` to HTTPS, but no HSTS |
| OTP policy ordering | Request a code with a non-allowed address | No email, no log entry, no exception |
| OTP guess limit | Deliberate wrong code, then 8 in a row | Lockout confirmed, exact threshold not pinned below 8 |

### Honest tradeoff #1: no per-path audit trail

Cloudflare's Access authentication log records the login event (allowed or blocked) at the application level, once per session. It does not record which specific path or object the authenticated session then requested. Per-request logging exists, but only via Cloudflare Logpush, an Enterprise-tier feature. For a one-off transfer like this, the practical fix is simpler than upgrading a plan: ask the recipient directly whether they got the file. A login-level confirmation plus a direct question closes the gap that per-request logging would otherwise exist to answer.

### Honest tradeoff #2: HSTS is zone-wide

Fixing the missing `Strict-Transport-Security` header isn't scoped to this one subdomain. It's a zone-level setting that touches everything on the domain. Worth doing for anything long-lived; not something I flipped on for a project meant to be built, used once, and left dormant.

---

## The gotchas that cost me time (collected)

**R2 needs a one-time, human-only toggle before any token works, regardless of scope.** The error (`"Please enable R2 through the Cloudflare Dashboard"`) reads exactly like a permissions failure. It isn't one; it's an account-level feature flag with no API path to flip it.

**The one-time PIN identity provider is invisible to a least-privilege token even after you create it.** `cf zero-trust identity-providers list` returns an empty array regardless of what actually exists on the account, because listing identity providers needs its own broader permission. Read the provider's UUID from its dashboard edit-link URL if you ever need it directly, and expect that any attempt to reference it explicitly in an API call will be rejected for the same reason.

**Renaming the Zero Trust team domain changes every login URL built on it, including any SAML entity ID baked into an existing SSO integration.** Check what's actually still wired to the old name before renaming; the rename itself goes through without warning you about what it breaks downstream.

**Angle-bracket placeholders in a runbook read as shell redirection, not as "fill this in."** Pasting `cf zero-trust access policies update <policy-id> --body '...'` literally into zsh fails with `zsh: no such file or directory: policy-id`, because the shell reads `<policy-id` as "redirect stdin from a file named policy-id." The command never runs, which can look identical to a silent no-op if you don't check. Naming placeholders explicitly (`<policy-id-from-step-3>`) doesn't fix the shell behavior, but it makes the mistake loud and obviously wrong on sight rather than something you discover later by re-reading the policy and finding it never changed.

---

## The repo

```
secure-doc-drop/
├── README.md          overview, current status
├── LICENSE             MIT
├── howto.md            full build + security-testing runbook
└── docs/
    ├── writeup.md       this post
    └── images/
        └── cover.jpg
```

`howto.md` is the actual operational reference: every command in this post, in order, with the exact permission set and the reasoning behind each exclusion, plus the full security-testing checklist from Act 7 written as a repeatable procedure rather than a story.

---

## Would I recommend it?

For a one-off, low-volume transfer of something genuinely sensitive to one named person: yes, without hesitation.

**Good at:** reproducible end to end from a scoped token with no standing broad grant; genuinely no password ever exists for anyone to create, lose, or relay; cheap enough to never leave the free tier for this use case.

**Bad at:** a few one-time steps (R2 enablement, OTP provider setup) still require a human in the dashboard no matter how the token is scoped, so it's not a pure zero-touch pipeline; audit visibility below the login event needs an Enterprise plan; the HSTS gap is a real, if narrow, residual risk that's genuinely zone-wide to close.

The lesson that outlasts this specific build: least privilege isn't a token you configure once and trust. It's a claim you have to exercise, scope boundary by scope boundary, and in this build nearly every interesting failure (the R2 toggle, the invisible identity provider, the `allowed_idps` rejection, the OTP that lied about sending) showed up exactly at one of those boundaries, not in the parts that were already permissioned to work.

---

*Build notes and the full runbook are in the companion repo: [github.com/tim-salvador/secure-doc-drop](https://github.com/tim-salvador/secure-doc-drop). Questions or corrections welcome.*

*Tim Salvador · [timsalvador.com/blog/secure-doc-drop](https://www.timsalvador.com/blog/secure-doc-drop/) · [github.com/tim-salvador](https://github.com/tim-salvador) · [linkedin.com/in/tim-salvador](https://linkedin.com/in/tim-salvador)*
