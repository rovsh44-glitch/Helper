# Release Notes 2026-12-23

## Scope

This update brings the public showcase back in line with the private core after the autumn work. It changes documents and the published topology snapshot only.

## Included

- **Topology snapshot 2026-12-23** (`docs/topology/`, GitHub Pages): rebuilt from the private core at commit `ce040c3d`. 3 380 tracked files (October snapshot: 3 109), 63 project edges, 9 037 file-graph edges. The largest dependency cycle group is down to 243 files (October: 290) and 308 files sit in any cycle (October: 348). The public page had been showing the October snapshot for two months.
- **Public status note 2026-12-23** (`docs/public/HELPER_PUBLIC_STATUS_2026-12-23.md`): the counted daily parity window (running since 2026-08-20, 51 counted snapshots, not certified), the move to .NET 10, the size of the knowledge base, and what is not claimed.
- **Corrections to stale statements:**
  - `FAQ.md` said the counted parity window "has not started yet". It started on 2026-08-20.
  - `docs/architecture-overview.md` said production stays on `net8.0` with a `net9.0` slice. Everything builds for `net10.0`.
  - `docs/product-roadmap.md` listed "start the counted parity-daily window" as future work.
  - `README.md` and `docs/one-pager.md` described the window as simply "not complete"; they now say what is met (the day count) and what is not (certification).
  - `README.md` now links the behavior-proof bundles in `docs/proof/` and lists both public proof repos.

## Correction (same day)

The first version of this update said the certification verdict was `NO-GO` for one reason. Recomputing the certification on the current snapshots gives six: the blind human evaluation and five protocol thresholds (two for latency, then helpfulness, citation precision and citation coverage). `README.md`, `FAQ.md`, `docs/one-pager.md`, `docs/product-roadmap.md` and the status note are corrected, and the status note now lists each reason.

## Not Included

- Runtime code, tests, operator scripts, evaluation corpora and internal audit records stay in the private core.
- No new source snapshot. The April 2026 snapshot described in `docs/repository-scope.md` remains the only one, and it is not maintained.
- No blind human evaluation result. None exists yet.

## Related Public Proof

- `rovsh44-glitch/helper-web-reliability-50-proof` and `rovsh44-glitch/helper-proof-bundle-lfl20` remain historical evidence, not current parity proof.
