# Fintech onboarding & activation optimization
**Independent product case study | November 2026 | Concept, not an Upstox commission**

## Executive decision
Prioritize a verification recovery and progress experience for first-time Indian retail investors. Do not change verification requirements or assume that the current Upstox app lacks these capabilities. This is a public-document-based concept to validate through product access, user research and telemetry before implementation.

**Artifacts:** `PRD.md`, `research-and-experiment.md`, `prototype.html` (clickable offline), `sources.md`. Open the HTML in a browser; no account, installation or personal details required.

### Opportunity and user journey
Public account-opening documentation establishes the need for identity/KYC and bank verification and digital signing. A customer who cannot complete a step may not know whether to retry, correct a document, wait for review, or seek help. This is a plausible friction hypothesis, not an observed user complaint. The companion analytics project demonstrates how to quantify this pattern using synthetic events; it is not independent proof of the hypothesis.

| Journey stage | User goal | Hypothesized friction | Proposed response |
|---|---|---|---|
| Sign-up | Understand requirements | Unclear documents and prerequisites | Readiness checklist |
| Identity/KYC | Verify identity | Mismatch, expired OTP or external provider outage | Reason-specific next action |
| Bank verification | Link eligible account | Unclear bank verification status | Explain status and safe next steps |
| E-sign | Review and sign | Interruption or signing failure | Resume and provider handoff |
| Review | Know when access is available | Uncertainty between pending and rejected | Status timeline and help |
| Activation | Explore investing tools | Unclear next step | Optional education/watchlist; no trade pressure |

### Public-document competitor review
| Dimension | Upstox | Groww | Zerodha |
|---|---|---|---|
| Digital account opening | App/web journey, KYC and bank verification | Online setup, document upload and e-sign | Online opening and identity verification |
| Identity verification | Help documentation covers KYC and Aadhaar/mobile issues | Aadhaar-linked mobile referenced for online e-KYC | Aadhaar/DigiLocker and verification instructions |
| Signing | Dedicated e-sign help | e-sign required in setup | Digital signature steps documented |
| Status/support | Help center, ticket and acknowledgement | Account creation help | Dedicated activation/status FAQ |

Sources and exact links are in `sources.md`. This is a documentation comparison, not a hands-on UX audit; no claims about competitor screen layout, conversion, feature absence or relative speed.

### Proposed customer outcome
Users can answer three questions at any point: What is done? What do I need to do next? What happens if I cannot complete it? The solution is a recoverable status card rather than a redesigned verification system.

### How to validate
Observe real onboarding sessions with consent, review anonymized reason-code frequencies, compare the current flow with the concept, and run an adequately powered experiment if compliant. Until then, all improvements remain proposals. No customer interviews or experiments have been performed.
