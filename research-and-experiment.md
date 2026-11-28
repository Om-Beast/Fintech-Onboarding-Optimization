# Discovery, prioritization and validation plan

## Discovery plan (not completed research)
Recruit 8–12 consenting first-time or recently onboarded retail investors across device types and familiarity with digital KYC. Use a sandbox or clickable prototype; never request PAN, OTP, Aadhaar, banking details or a real application. Include accessibility needs where feasible. Ask participants to explain what happens next, recover from a simulated OTP timeout, identify pending status and find help. Capture task success, time, misinterpretations and anonymized notes. Obtain consent and avoid recording personal data. Do not generalize small-sample results to the whole customer base.

Hypothesized segments: first-time investors needing guidance, returning applicants recovering from interruption, applicants awaiting verification review. Validate rather than label these as research findings.

## Prioritization (illustrative RICE)
Reach = hypothetical eligible users per quarter, Impact = 0.25–3 scale, Confidence = fraction, Effort = person-months. These are assumptions for ordering discussion, not company estimates.

| Initiative | Reach | Impact | Confidence | Effort | RICE |
|---|---:|---:|---:|---:|---:|
| Reason-specific recovery | 6000 | 2 | 0.60 | 2 | 3600 |
| Progress/status center | 9000 | 1 | 0.60 | 2 | 2700 |
| Readiness checklist | 9000 | 0.5 | 0.50 | 1 | 2250 |
| Optional education after activation | 5000 | 0.5 | 0.50 | 2 | 625 |

Recommendation: validate the first two together for coherence, instrument separately to understand interaction; separate variant experiments later if attribution matters.

## A/B test design (proposed)
- Population: eligible new individual online KYC starters; exclude test accounts, duplicates and ineligible flows using rules fixed before assignment.
- Assignment: 50/50 stable user-level assignment at KYC start, stratified by platform if necessary; control = approved current journey; treatment = recovery/status experience. Intent-to-treat denominator includes every eligible assigned starter with matured observation window.
- Primary endpoint: KYC completion within seven days. Illustrative planning baseline 79%, detectable increase to 82% (+3 percentage points), two-sided alpha 0.05, power 80%. Normal-approximation sample size approximately 2,737 per arm before allowance for invalid observations; plan 3,050 per arm subject to actual baseline and power calculation.
- Run until required sample and full seven-day follow-up, cover complete weekly cycles, avoid unplanned peeking; check allocation mismatch and telemetry before reading treatment effects. Report absolute difference, confidence interval and denominators; secondary outcomes are exploratory unless multiplicity addressed.
- Guardrails: zero tolerance for verification bypass or PII exposure; pre-agree non-inferiority margins for rejection, duplicate submissions and support contacts with compliance/engineering. No release solely because conversion improved.
- Success: statistically supported primary improvement, no material guardrail degradation and operational readiness. Otherwise investigate, revise or reject the proposal. No experimental uplift claimed.

## Interview prompts
1. How do you know whether verification is complete? 2. What would you do after this error? 3. What does pending review mean to you? 4. Can you find help without entering private details? 5. What information would make you confident to return later?
