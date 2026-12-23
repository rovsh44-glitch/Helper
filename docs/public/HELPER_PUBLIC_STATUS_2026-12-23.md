# HELPER Public Status - 2026-12-23

Publication classification: PUBLIC-SAFE STATUS NOTE

This note is the public-safe status text for the `rovsh44-glitch/Helper` showcase. It is intentionally narrower than the private engineering state and supersedes the 2026-08-19 note.

**Correction, 2026-12-23 (same day).** The first version of this note said the certification verdict was `NO-GO` for one reason, the blind human evaluation. That was wrong. It was taken from a status summary that still quoted a certification report generated in May. Recomputing the certification on the current snapshots gives six reasons: the blind human evaluation and five protocol thresholds. The sections below are corrected; the numbers in them were right and are unchanged.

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
- The certification looks at the latest 14 counted dates. They run from 2026-12-03 to 2026-12-23 and span 21 calendar days, so "the 14-day window" here means 14 measurement dates, not 14 consecutive days.
- In those 14 dates the conversation success rate is 1.00 on every date. This rate checks formal signals of each response (for example, that a clarification asks a question, or that a research answer carries at least one source), not whether the content is correct. Each run executes 240 scenarios, which are 60 distinct tasks repeated four times, from three of the seven scenario families.
- In those 14 dates citation precision - the share of claims in the answers that the automated verifier could match to the cited evidence - is between 0.69 and 0.84.
- Every snapshot records zero security incidents, zero open P0/P1 defects and a passing release baseline. The first two are declared by the operator.
- Every snapshot is recorded at the `live_non_authoritative` evidence level.

### Why the verdict is NO-GO

The count of dates is met. The verdict is `NO-GO` for six reasons.

- **The blind human evaluation is not authoritative.** The protocol asks for at least 200 dialogs scored by at least 4 reviewers; the only existing sample has 12 dialogs.
- **Latency, two thresholds (first token within 1.2 s locally and 2.0 s over the network).** Not met on any of the 14 dates. Both fields currently carry the same value, the mean time of a full answer (8.1 to 13.1 s), so the time to the first token is not measured separately.
- **Helpfulness (at least 4.3).** Not met on any date. There are no user votes, and the absence of votes is recorded as zero. This is a missing measurement, not a low score.
- **Citation precision (at least 0.85).** Not met on any of the 14 dates (0.69 to 0.84).
- **Citation coverage (at least 0.70).** Met on 13 dates, missed on 2026-12-06. This field currently carries the same ratio as citation precision.

## What Is Not Claimed

- Human-level parity is not proven.
- The 14-day counted parity window is not certified. Having enough counted dates is not the same as passing certification.
- A conversation success rate of 1.00 does not mean the answers were correct. It means the formal conditions of the automated scenarios were met.
- No blind human evaluation result is published, and no authoritative one exists yet. A new blind round is being prepared.
- The daily numbers come from the project's own automated graders on a fixed scenario set that the developers know. They show that the system is stable from day to day on that set; they do not show how it compares with people, and they do not show how it performs on questions it has not seen.

## Public Wording To Use

- "The counted daily parity window has been running since 2026-08-20; it has enough counted dates but is not certified."
- "The certification verdict is NO-GO: the blind human evaluation is not authoritative, and the thresholds for latency, helpfulness and citation precision are not met."
- "Daily measurements are automated, check formal conditions and run on a fixed scenario set; parity is not claimed."

## Public Wording To Avoid

- "HELPER has proven human-level parity."
- "The only thing missing is the human evaluation."
- "HELPER completed the 14-day parity window" (without the words "not certified").
- "HELPER scores 100%" (without naming the fixed scenario set and the automated graders).
- "The indexed reference texts are published" (they are copyrighted works indexed locally; only aggregate counts are public).

## Disclosure Boundary

Do not publish private paths, raw runtime logs, local-library source text, secrets, private artifacts, evaluation questions or answers, blind-evaluation materials, or unsanitized internal audit records. The showcase topology page stays a sanitized build: structure (names, sizes, dependency graphs, package manifest) is public, content is not; docs and eval file names stay anonymous.
