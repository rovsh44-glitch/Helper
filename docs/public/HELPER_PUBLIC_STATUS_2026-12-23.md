# HELPER Public Status - 2026-12-23

Publication classification: PUBLIC-SAFE STATUS NOTE

This note is the public-safe status text for the `rovsh44-glitch/Helper` showcase. It is intentionally narrower than the private engineering state and supersedes the 2026-08-19 note.

## Current Position

Since the August note the private HELPER core has moved in four directions:

1. **The counted daily parity window is running.** It started on 2026-08-20. Each counted day the production build answers a fixed scenario set with the live local models and live web access, and automated graders score the result into a daily snapshot. By 2026-12-23 there are 51 counted daily snapshots. The window is not certified; see the next section.
2. **One target framework, .NET 10.** All 24 projects (15 production, 9 test) build for `net10.0` from a single shared build property. The production runtime has run on .NET 10 since 2026-11-27. The earlier `net8.0` / `net9.0` split is retired.
3. **The structure grew while its dependency cycles shrank.** Between the 2026-08-31 and 2026-12-23 topology snapshots the tracked-file count went from 3 005 to 3 380, the largest strongly connected group of the file-level import graph went from 318 files to 243, and the number of files in any cycle went from 372 to 308. The series is published in `docs/topology/TREND.md`.
4. **The local knowledge base is larger.** It now holds 43 domain collections and about 1.07 million indexed passages (August: about 33 domains and on the order of 900k passages).

The publication model is unchanged and was reconfirmed on 2026-12-23: a private core, this public showcase, and separate public proof repos. No source snapshot has been published since April 2026.

## What The Daily Window Shows (public-safe summary)

All numbers below are read from the daily snapshots of the private core. They are signals, not certification.

- 51 counted daily snapshots between 2026-08-20 and 2026-12-23. The days are not consecutive: 12 in August, 2 in September, none in October, 21 in November, 16 in December.
- The real-model evaluation status is authoritative in 43 of the 51 snapshots and failing in 8: six between 2026-08-20 and 2026-09-02, one in November, one in December.
- In the latest 14 counted days (2026-12-03 to 2026-12-23) the conversation success rate is 1.00 on every day, and citation precision - the share of claims in the answers that the automated verifier could match to the cited evidence - is between 0.69 and 0.84.
- Every snapshot records zero security incidents, zero open P0/P1 defects and a passing release baseline.
- Every snapshot is still classed `live_non_authoritative` as a whole, because the blind human evaluation behind it is not authoritative.
- The certification verdict is `NO-GO`. The day count is met (no counted days are missing); the one remaining reason is that the blind human evaluation is not authoritative.

## What Is Not Claimed

- Human-level parity is not proven.
- The 14-day counted parity window is not certified. Having enough counted days is not the same as passing certification.
- No blind human evaluation result is published, and no authoritative one exists yet. A new blind round is being prepared.
- The daily numbers come from the project's own automated graders on a fixed scenario set that the developers know. They show that the system is stable from day to day on that set; they do not show how it compares with people, and they do not show how it performs on questions it has not seen.

## Public Wording To Use

- "The counted daily parity window has been running since 2026-08-20; it has enough counted days but is not certified."
- "The certification verdict is NO-GO until a blind human evaluation is authoritative."
- "Daily measurements are automated and run on a fixed scenario set; parity is not claimed."

## Public Wording To Avoid

- "HELPER has proven human-level parity."
- "HELPER completed the 14-day parity window" (without the words "not certified").
- "HELPER scores 100%" (without naming the fixed scenario set and the automated graders).
- "The indexed reference texts are published" (they are copyrighted works indexed locally; only aggregate counts are public).

## Disclosure Boundary

Do not publish private paths, raw runtime logs, local-library source text, secrets, private artifacts, evaluation questions or answers, blind-evaluation materials, or unsanitized internal audit records. The showcase topology page stays a sanitized build: structure (names, sizes, dependency graphs, package manifest) is public, content is not; docs and eval file names stay anonymous.
