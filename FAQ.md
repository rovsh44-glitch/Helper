# FAQ

## What is HELPER?

HELPER is a local-first product shell that combines a React UI, an API host, and a backend runtime for research, planning, generation, and operator-guided execution.

## Is human-level parity achieved?

No. The current repository does not honestly support that claim. Canonical parity evidence is still incomplete.

## Is blind human evaluation complete?

No. Tooling exists and a new blind round is being prepared, but no authoritative blind reviewer corpus exists yet.

## Is the `14-day` parity window complete?

Not as a certified result. The counted daily window started on 2026-08-20, and by 2026-12-23 it had collected 51 counted daily snapshots, which is more than the 14 dates the window needs. The certification verdict is still `NO-GO`. The blind human evaluation is not authoritative, and over the latest 14 counted dates the protocol thresholds for latency, helpfulness and citation precision are not met; citation coverage missed its threshold on one date. Two of these are measurement gaps rather than measured results: both latency fields carry the full answer time, and helpfulness has no votes and is recorded as zero. The window does not support a parity claim. See `docs/public/HELPER_PUBLIC_STATUS_2026-12-23.md`.

## Is this repository meant to be pushed public as-is?

This repository is already the curated public showcase. The private engineering core is separate.

## Does this repository include a hosted product?

No hosted public SaaS is promised here. The repository is set up for local operation and operator-managed environments.

## Can I contribute prompts or apply as a reviewer?

Yes. Use the published issue forms in the curated public showcase repository.

## Where should I start reading?

Start with:

- `README.md`
- `docs/one-pager.md`
- `docs/architecture-overview.md`
- `docs/repository-scope.md`

## Where is the honest source of truth for current claims?

Use:

- `README.md`
- `docs/public/HELPER_PUBLIC_STATUS_2026-12-23.md`
- `docs/repository-scope.md`
- `docs/proof/README.md`
- `https://github.com/rovsh44-glitch/helper-web-reliability-50-proof`
