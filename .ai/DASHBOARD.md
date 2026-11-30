# Kamna weekly scorecard

Generated (UTC): 2026-11-30T11:31:46.314146+00:00
Window (UTC): 2026-11-23T11:31:46.314146+00:00 through 2026-11-30T11:31:46.314146+00:00 (rolling seven days)
TARGETS status: not recorded
Targets in this report are observations or proposals only; this Action never approves or changes a target.
18+ collection and monetization: OFF.

## Product readings

| Metric | This-week reading | Proposed target / gate |
|---|---|---|
| Approved general-audience works | not measured (public gallery API unavailable) (public approved-gallery total) | N = 50 (assumption, pending Yes) |
| General-audience categories | 9 (adult category excluded) | No growth target set |
| Anonymous download E2E | not measured — requires an approved work and the T-020 anonymous E2E procedure | Required release gate: pass the anonymous view-to-download path for a real approved general-audience work; no numeric success-rate target |
| Search response time | not measured — T-016 requires approved works and a repeatable timing run | No millisecond target until a representative baseline exists |
| Mobile performance | not measured — T-018 real-device/Lighthouse baseline is pending | No numeric budget set |
| Accessibility | not measured — T-018 audit is pending | No aggregate score or numeric defect budget set |

## Earnings gates

No earning feature is enabled; each step still needs current provider-policy checks and a separate owner Yes.
| Step | Weekly status |
|---|---|
| Ads | OFF; assumptions and gates are in docs/product/TARGETS.md |
| Affiliate links | OFF; assumptions and gates are in docs/product/TARGETS.md |
| Print/product links | OFF; assumptions and gates are in docs/product/TARGETS.md |

## Relay-system readings

| Metric | This-week reading |
|---|---|
| New-agent resume time | not measured — no consistent resume-start and first-action timestamps |
| Truly independent review share | not measured — complete task/reviewer/account linkage is not yet consistent |
| CI green rate | 1/1 successful scored runs (100.0%; observed, no target set); completion-time proxy=updated_at; scanned=261 runs; skipped=0, cancelled=0 |
| Repeated error types | not measured — error causes are free text without a normalized type taxonomy |
| Stale-lock takeovers | 0 explicitly documented in the seven-day window; count only, not a target |
| Tasks per session | not measured — the Session trailer is an account/tool label, not a unique session ID |

Target definitions, baselines, measure-by dates, and gate details: docs/product/TARGETS.md.
This Action reports observations only; it never edits or approves a target.

## Relay health
- Active agent: manus-1.
- Current task: T-033 — polish artwork detail, creator profile and anonymous download UI. T-017 was independently reviewed and accepted immediately before this claim; details in `.ai/REVIEWS/2026-11-12-t017-implementation-review.md`.
- Heartbeat: 2026-11-12T04:30:23Z. (age: unknown)
- Stale lock (>=10m): no active task lock
- Tasks: todo 18; in progress 1; done 14; blocked 2
- Pending owner questions: 1
- Dated error-table entries recorded: 12 (not equivalent to repeated error types)

## Flags
- owner questions are open
