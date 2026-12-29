# secure-doc-drop

A reproducible setup for sending one sensitive file to one specific person
without emailing it as an attachment and without handing anyone a password to
manage.

It puts the file in a private Cloudflare R2 bucket, exposed only through a
custom hostname gated by Cloudflare Access. The recipient authenticates with
a one-time PIN emailed directly to their address by Cloudflare — nobody
invents, transmits, or stores a shared secret. Access sits at the edge, so an
unauthenticated request is redirected to the login challenge before it ever
reaches the file.

Built entirely with Cloudflare's official [`cf`](https://developers.cloudflare.com/cf/)
CLI, using an API token scoped to the minimum permissions the task actually
needs (see `docs/howto.md` for exactly which permissions, and which ones were
deliberately left out).

## Contents

- [`docs/howto.md`](docs/howto.md) — the full writeup: architecture,
  dependencies, the least-privilege token setup and the permission
  boundaries hit while building it, step-by-step build commands, a security
  testing checklist with confirmed OTP brute-force protections, a
  deliverability gotcha found during testing, and the runbook for using it
  for a real transfer.

## Status

Built, security-tested, and used for a real sensitive-document transfer end
to end: recipient authenticated via one-time PIN, receipt was confirmed, and
the files were deleted from storage immediately afterward.
