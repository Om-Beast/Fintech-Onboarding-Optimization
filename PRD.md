# PRD — Verification recovery and progress center
**Status:** Proposed • **Scope:** individual retail online account opening • **Owner:** Product/CX (proposed) • **Dependencies:** KYC provider, compliance, identity, support, analytics, design

## Problem and hypothesis
When verification is interrupted, a user may not know whether the failure is actionable or whether the application is still under review. Showing a clear status, saved progress and safe, reason-specific next steps may improve KYC completion and reduce avoidable support contacts without weakening identity checks.

## Goals and non-goals
Goal: increase successful KYC completion within seven days of starting verification; reduce repeat contacts and uncertainty. Non-goals: bypass KYC, shorten regulatory checks, promise activation times, collect documents in this prototype, alter provider rules, offer financial advice or encourage trading.

## User stories and acceptance criteria
| ID | Story / requirement | Acceptance criteria |
|---|---|---|
| P0-1 | As an applicant, I can see completed and pending milestones. | Show status from authoritative server, last updated time and next allowed action. Never show completed if provider state is pending or unknown. |
| P0-2 | I can understand a recoverable verification failure. | Map allowlisted error categories to plain-language guidance; no raw provider message, identity data or exact internal fraud reason. Show alternative supported contact path. |
| P0-3 | I can retry or resume. | Retry only where permitted, prevent duplicate submissions, respect provider rate limits; disabled when pending or not eligible. Reopening the app restores authorized saved progress. |
| P0-4 | I can access help without repeating sensitive details. | Provide help/ticket entry with opaque application reference where authorized; no PAN/Aadhaar, bank number, OTP or document image in analytics/support prefill. |
| P0-5 | I can understand pending/rejected states. | Pending communicates review without promised SLA; rejected provides safe approved guidance, no retry unless authorized. Unknown state remains unknown and offers refresh/help. |
| P1-1 | I can learn what to do after activation. | Optional watchlist or education; no requirement to deposit or trade. |
| P1-2 | I can access the experience reliably. | Keyboard navigation, accessible status labels, contrast, responsive layout and plain language; local-language copy reviewed before rollout. |

## State model and failure handling
`not_started → in_progress → pending_review → verified` or `action_required` / `rejected`; a provider-confirmed correction can move `action_required → in_progress`. `unknown` is a presentation fallback, not a provider state. Verified is terminal for this flow unless an authorized compliance process supersedes it. Backend must enforce valid transitions, deduplicate provider callbacks, and avoid overriding newer status with stale events. Prototype illustrates UI only; it does not implement or simulate real verification infrastructure.

| Reason | UI guidance | Retry policy |
|---|---|---|
| OTP expired | Request another code through secure provider flow | Respect provider cooldown |
| Document mismatch | Check that official details match; follow approved correction process | Only permitted correction path |
| Provider unavailable | Save progress; try again later or get help | Bounded retries; no auto-loop |
| Pending review | No action needed; status can be refreshed | No repeat submission |
| Unknown / rejected | Use approved support channel | No generic retry |

## Measurement specification
Primary: unique users completing KYC within 7×24 hours of first KYC start / eligible randomized KYC starters. Secondary: 7-day support contact rate, recovery after first actionable error, median time to completion (completed users only, interpret selection bias), activation within 14 days. Guardrails: verification rejection, duplicate submissions, fraud/compliance incidents, accessibility issues, support reopen rate and technical error rate. Compare by assigned arm, not only exposed users.

Instrumentation: `kyc_started`, `verification_error`, `recovery_viewed`, `retry_requested`, `verification_retry`, `kyc_completed`, `esign_completed`, `account_activated`, `support_contacted`, `experiment_assigned`. Common fields: pseudonymous ID, timestamp, platform, session ID, flow version, assignment, coarse allowlisted reason category. No sensitive values or document content. Deduplicate with unique event ID. Use approved retention and access rules.

## Rollout and operational readiness
1. Compliance/support/design sign-off; instrument baseline, verify event parity and data minimization.
2. Usability sessions and accessibility checks; resolve blocking failures.
3. Internal testing and small controlled rollout; monitor errors and contact volume, with kill switch to approved existing flow.
4. Randomized test; expand only after primary and guardrail review. Provider outages, inconsistent state, verification bypass or exposed PII trigger immediate halt and investigation.

## Open decisions
Confirm existing Upstox features, provider error taxonomy, permitted retry limits, authoritative status API, escalation rules, supported languages and actual baseline before implementation. None has been verified with internal access.
