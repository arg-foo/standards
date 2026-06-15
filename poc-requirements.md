# Product POC — Acceptance Criteria & Evaluation Scorecard

**Environment profile:** Highly secured / regulated. Emphasis on data security, auditability, observability, interoperability, observability-driven insight, and budget discipline.

---

## How to Use This Document

1. **Set baselines first.** Several criteria (MTTR, diagnosis time, cost-per-transaction, current throughput) only mean something against a recorded "before" number. Capture these *before* the POC starts.
2. **Classify every criterion as Gate or Scored.**
   - **Gate (G)** = must-pass. A failure here fails the POC regardless of other scores. Used for non-negotiables (core security, auditability, critical compliance, core functional fit).
   - **Scored (S)** = weighted contribution to an overall score.
3. **Score on a consistent scale.** Suggested 0–5: `0 = not supported`, `1 = major gap`, `2 = partial w/ heavy workaround`, `3 = meets minimum`, `4 = strong`, `5 = exceeds / best-in-class`.
4. **Demand evidence, not assertion.** For a secured-environment audience, "the vendor says it's secure" is not acceptable. Every row has a verification method: hands-on test, config inspection, log review, vendor attestation, or contract clause.
5. **Weight by priority.** Apply a weight (e.g. 1–5) to each Scored criterion so the rollup reflects what actually matters to the organisation.

**Rollup formula (Scored items):** `Overall = Σ(score × weight) / Σ(5 × weight) × 100%`
**Gate items:** reported separately as PASS / FAIL / CONDITIONAL — they do not average into the percentage.

---

## 1. Data Security  *(predominantly Gate)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 1.1 | Encryption in transit | G | TLS 1.2+ enforced on all channels; no plaintext fallback | Network capture / config review |
| 1.2 | Encryption at rest | G | AES-256 or equivalent, including backups & temp storage | Config review / attestation |
| 1.3 | Key management & ownership | G | Integrates with your KMS/HSM/vault; BYOK/CMK where required | Hands-on integration test |
| 1.4 | Data residency & sovereignty | G | Data processed *and* stored only in approved regions | Architecture review / contract |
| 1.5 | Access control model | G | RBAC/ABAC, least-privilege, maps to your roles | Hands-on config |
| 1.6 | Identity integration (SSO/MFA) | G | SAML/OIDC with your IdP; MFA enforceable | Hands-on integration test |
| 1.7 | Tenant / data isolation | G | No co-mingling; isolation model acceptable for your risk tier | Architecture review |
| 1.8 | Data lifecycle & erasure | S | Retention, deletion, right-to-erasure enforceable & verifiable | Hands-on test |
| 1.9 | Certifications & attestations | G | SOC 2 Type II / ISO 27001 / FedRAMP etc. as applicable | Document review |
| 1.10 | Vulnerability & patch posture | S | Recent pen-test, CVE disclosure process, patch cadence documented | Document review |
| 1.11 | Hardening to internal standards | S | Can be hardened to your baseline (e.g. CIS Benchmarks) | Config review |

## 2. Data Privacy  *(distinct from security — often missed)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 2.1 | PII handling & data minimization | G | Collects/processes only what's needed; documented data inventory | Architecture / DPA review |
| 2.2 | Anonymization / pseudonymization | S | Supports masking/tokenization where required | Hands-on test |
| 2.3 | Consent & purpose limitation | S | Data used only for stated purpose; consent tracked if applicable | DPA / config review |
| 2.4 | Sub-processor transparency | G | Full list of sub-processors & their locations disclosed | Contract / DPA |
| 2.5 | Cross-border transfer safeguards | G | Lawful transfer mechanism in place (SCCs, adequacy, etc.) | Legal review |

## 3. Auditability  *(predominantly Gate)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 3.1 | Audit coverage completeness | G | Logs who/what/when/where/source for all sensitive actions | Log inspection |
| 3.2 | Immutable / tamper-evident logs | G | Logs signed/hashed; cannot be silently altered | Hands-on test |
| 3.3 | Privileged-action tracking | G | Superuser/admin activity flagged & separable | Log inspection |
| 3.4 | Log export to SIEM | S | Streams/exports to your SIEM in a usable format | Integration test |
| 3.5 | Retention for compliance window | G | Configurable retention meets your regulatory period | Config review |
| 3.6 | Compliance evidence reporting | S | Generates reports mapped to your frameworks on demand | Hands-on test |
| 3.7 | Non-repudiation | S | Log integrity independently verifiable | Hands-on test |

## 4. Observability

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 4.1 | Metrics exposure | S | Health/performance/usage metrics in open format (Prometheus/OpenMetrics) | Integration test |
| 4.2 | Structured logging | S | JSON/parseable, not free-text | Log inspection |
| 4.3 | Distributed tracing | S | OpenTelemetry or equivalent, end-to-end | Hands-on test |
| 4.4 | Real-time alerting | S | Threshold alerts routed to your tooling (PagerDuty/Opsgenie) | Integration test |
| 4.5 | Dashboards & visibility | S | Feeds operational dashboards (availability, latency, error, throughput) | Hands-on review |
| 4.6 | Granularity | S | Component/service-level, not just aggregate up/down | Hands-on review |
| 4.7 | Self-observability | S | The product's *own* health is monitorable (Day-2 ops) | Hands-on review |

## 5. Insights Gained from Observability

*This dimension measures whether observability produces value, not just data.*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 5.1 | Actionable insight generation | S | Surfaces issues previously invisible (bottlenecks, anomalies) | POC trial outcomes |
| 5.2 | Root-cause acceleration | S | Measurable drop in MTTD/MTTR vs baseline | Baseline vs trial |
| 5.3 | Trend & capacity insight | S | Enables usage/capacity forecasting from history | Hands-on review |
| 5.4 | Security/anomaly signal | S | Feeds meaningfully into threat detection | POC trial outcomes |
| 5.5 | Decision support / consumability | S | Insights usable by non-specialists | Stakeholder review |
| 5.6 | Signal-to-noise ratio | S | Low false-positive rate; alerts are relevant | POC trial outcomes |

## 6. Tech Interoperability

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 6.1 | API completeness & stability | G | Documented REST/gRPC covering functions you must automate | Hands-on test |
| 6.2 | Open-standards compliance | S | OAuth/OIDC/OpenAPI/OTel over proprietary lock-in | Architecture review |
| 6.3 | Existing-stack integration | G | Connects to your DBs, queues, auth, pipelines | Integration test |
| 6.4 | Data-format compatibility | S | Ingests/exports your formats without lossy transforms | Hands-on test |
| 6.5 | Deployment-model fit | G | Deploys into your model (on-prem / private cloud / air-gapped / K8s) | Hands-on deploy |
| 6.6 | Extensibility | S | Webhooks/SDKs/plugins for custom integration | Hands-on test |
| 6.7 | Portability / exit | S | Data + config exportable in usable form; no lock-in | Hands-on test |
| 6.8 | Future-state alignment | S | Compatible with planned (not just current) architecture | Architecture review |

## 7. Network & Connectivity Architecture  *(critical in secured envs)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 7.1 | Air-gap / offline support | G/S | Operates in segmented or disconnected networks if required | Hands-on deploy |
| 7.2 | Network segmentation fit | G | Respects your zoning; no unexpected lateral access | Architecture review |
| 7.3 | Egress / outbound control | G | Outbound endpoints knowable & allowlistable; no surprise call-home | Network capture |
| 7.4 | Private connectivity | S | Supports PrivateLink/VPC peering/private endpoints | Hands-on test |
| 7.5 | Proxy & firewall compatibility | S | Works behind your proxy and firewall rules | Hands-on test |

## 8. Functional Fit  *(the "does it actually do the job" dimension — partly Gate)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 8.1 | Must-have requirements coverage | G | Delivers all designated must-haves | Hands-on test |
| 8.2 | Nice-to-have coverage | S | Delivers prioritised nice-to-haves | Hands-on test |
| 8.3 | Workflow fit | S | Matches how your people work; minimal forced process change | User trial |
| 8.4 | Edge-case handling | S | Copes with your real, messy scenarios — not just happy path | Hands-on test |
| 8.5 | Configurability / customization | S | Tailorable to your needs, ideally without custom code | Hands-on test |
| 8.6 | Data quality & integrity | S | Validation, consistency checks, corruption detection | Hands-on test |
| 8.7 | Concurrency / multi-user | S | Correct behaviour under many simultaneous users | Load test |

## 9. Performance & Scalability  *(expanded — see §15 for depth)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 9.1 | Baseline performance | G | Meets latency/throughput targets on realistic data | Load test |
| 9.2 | Scales to full rollout | G | Handles projected production volume, not just pilot | Stress test |
| 9.3 | Predictable degradation | S | Graceful, known degradation curve under load | Stress test |
| 9.4 | Elasticity | S | Scales up *and* down; no manual heroics | Hands-on test |
| 9.5 | Resource footprint | S | Compute/storage/network it consumes is acceptable | Monitoring during POC |
| 9.6 | Known ceilings/limits | S | Hard limits documented and above your needs | Document + test |

## 10. Reliability, Availability & Resilience

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 10.1 | SLA / uptime guarantee | G | Contractual availability meets your requirement | Contract review |
| 10.2 | Disaster recovery (RTO/RPO) | G | Meets your RTO/RPO; **test an actual restore** | Hands-on DR test |
| 10.3 | High availability / failover | S | Survives component failure without data loss | Failure-injection test |
| 10.4 | Graceful degradation | S | Sensible behaviour when dependencies are down | Failure-injection test |
| 10.5 | Backup integrity | S | Backups complete, restorable, verified | Hands-on restore |

## 11. Usability & Adoption

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 11.1 | End-user experience | S | Real users (not just evaluators) find it workable | User trial |
| 11.2 | Learning curve / time-to-productivity | S | New user productive within acceptable time | User trial |
| 11.3 | Admin / operator experience | S | Day-2 operations burden is reasonable | Operator trial |
| 11.4 | Training burden | S | Training effort & materials acceptable | Vendor review |
| 11.5 | Change-management readiness | S | Org readiness assessed; resistance manageable | Stakeholder review |
| 11.6 | Accessibility | S/G | WCAG / Section 508 compliance where mandated | Audit / VPAT review |

## 12. Vendor, Support & Viability

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 12.1 | Support quality & SLAs | S | Response times, escalation, coverage hours meet need | POC support experience |
| 12.2 | Vendor financial viability | S | Stable; unlikely to disappear (matters in regulated switching) | Due diligence |
| 12.3 | Roadmap alignment | S | Product heading where you need it | Roadmap review |
| 12.4 | Documentation quality | S | Complete, accurate, current | Hands-on use |
| 12.5 | Reference customers | S | Comparable orgs in your sector/regulatory context | Reference calls |
| 12.6 | Incident response & breach SLA | G | Defined IR process & breach-notification timeline | Contract / DPA |
| 12.7 | Vendor business continuity | S | Vendor's own BCP covers their infra dependencies | Due diligence |
| 12.8 | Supply-chain security | S | SBOM available; dependency & artifact provenance addressed | Document review |

## 13. Implementation, Migration & Onboarding

*(Data migration expanded in §14.)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 13.1 | Deployment effort & timeline | S | Realistic path-to-production with required resources | Estimate review |
| 13.2 | Upgrade / patching path | S | Updates are low-disruption and well-defined | Hands-on test |
| 13.3 | Test / non-prod environment support | S | Sandbox/staging available; safe to test with test data | Hands-on test |
| 13.4 | Onboarding & security review process | S | Vendor cooperates with your security questionnaire/process | POC experience |

## 14. AI / ML Governance  *(include if the product uses AI — increasingly standard)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 14.1 | Training-data usage & opt-out | G | Your data is **not** used to train vendor models without consent | Contract / DPA |
| 14.2 | Model transparency | S | Model behaviour, version, and limitations documented | Document review |
| 14.3 | Accuracy / hallucination control | S | Output reliability acceptable for the use case | Hands-on test |
| 14.4 | Bias & fairness | S | Bias considerations documented & acceptable | Document review |
| 14.5 | Explainability / auditability of decisions | S | AI-driven decisions can be explained & logged | Hands-on test |
| 14.6 | Data leakage controls | G | No sensitive data leaks via prompts/outputs/logs | Hands-on test |

## 15. Legal, Compliance & Contractual

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 15.1 | Licensing terms | S | Usage limits, true-up, renewal/price-increase terms acceptable | Contract review |
| 15.2 | Data Processing Agreement | G | DPA covers your regulatory obligations | Legal review |
| 15.3 | Liability & indemnification | S | Acceptable allocation of risk | Legal review |
| 15.4 | Regulatory alignment | G | Meets the specific frameworks binding your environment | Compliance review |
| 15.5 | IP & data ownership | G | You own your data, configs, and any derived insights/models | Contract review |

## 16. Budget & Commercial

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 16.1 | Transparent pricing model | G | Full cost knowable upfront; dimensions clear | Quote review |
| 16.2 | Total cost of ownership | S | License + implementation + integration + training + maintenance | TCO model |
| 16.3 | Hidden-cost exposure | S | Overages, premium gating, support, egress fees identified | Quote + contract |
| 16.4 | Cost scalability | S | Cost grows predictably & acceptably from POC to rollout | TCO model |
| 16.5 | Cost vs. value | S | Quantified benefit justifies spend | Benefit analysis |
| 16.6 | Budget fit | G | Projected cost within approved envelope | Budget check |

## 17. Risk & Governance

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 17.1 | Rollback / exit plan | G | Clear disengagement path if rollout fails | Plan review |
| 17.2 | Risk register | S | Risks identified with severity & mitigation | Document review |
| 17.3 | Stakeholder sign-off authority | G | Defined approvers and evidence they require | Governance review |
| 17.4 | Strategic / cultural fit | S | Aligns with org strategy & direction | Stakeholder review |
| 17.5 | Time-to-value | S | Benefit materialises within acceptable horizon | Estimate review |

## 18. Identity & Access Lifecycle  *(IAM depth — beyond SSO/MFA in §1)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 18.1 | Automated provisioning / deprovisioning | G | SCIM or equivalent; joiner-mover-leaver handled — a departed user loses access promptly | Hands-on test |
| 18.2 | Privileged Access Management (PAM) | S | Integrates with your PAM; privileged access is brokered, not standing | Integration test |
| 18.3 | Just-in-time / time-bound access | S | Elevated access can be granted temporarily and auto-expires | Hands-on test |
| 18.4 | Privileged session recording | S | Admin/superuser sessions can be recorded for review | Hands-on test |
| 18.5 | Service / machine identity | G | Non-human identities (API keys, service accounts) are managed & rotatable | Config review |
| 18.6 | Credential & secret rotation | S | Keys/secrets/certs rotate without downtime | Hands-on test |
| 18.7 | Break-glass / emergency access | S | Defined, logged, auditable emergency-access path | Process + log review |

## 19. Threat Detection & Security Operations  *(active security — distinct from passive audit logs in §3)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 19.1 | SIEM / SOAR integration | S | Feeds your detection & response pipeline, not just stores logs | Integration test |
| 19.2 | Behavioral anomaly detection | S | Flags unusual access/usage patterns | Hands-on test |
| 19.3 | DLP integration | S | Works with your data-loss-prevention controls | Integration test |
| 19.4 | Threat-intel & IOC support | S | Can consume/act on indicators of compromise | Config review |
| 19.5 | Confidential computing / data-in-use | S | Sensitive processing in enclaves / encrypted memory where required | Architecture review |
| 19.6 | Zero-trust alignment | S | No implicit trust; verifies every request | Architecture review |

## 20. Cryptographic Assurance

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 20.1 | Validated crypto modules | G/S | FIPS 140-2/140-3 (or your equivalent) validated where mandated | Document review |
| 20.2 | Cryptographic agility | S | Algorithms are configurable/replaceable, not hard-coded | Config review |
| 20.3 | Post-quantum readiness | S | Vendor has a credible PQC migration roadmap | Roadmap review |
| 20.4 | Certificate management | S | Supports your CA/PKI; cert lifecycle handled | Hands-on test |

## 21. Vendor Personnel & Supply-Chain Trust  *(high-priority for hardened environments)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 21.1 | Personnel vetting / clearances | G/S | Vendor staff with data access are background-checked / cleared as required | Due diligence |
| 21.2 | Ownership & country-of-origin (FOCI) | G | Foreign ownership/control acceptable; not on a restricted-vendor list | Due diligence |
| 21.3 | Insider-threat controls | S | Vendor has documented insider-threat program | Attestation review |
| 21.4 | Physical data-center security | S | Facilities meet your physical-security bar | Attestation / audit |
| 21.5 | Software provenance & signing | S | Artifacts are signed; build pipeline integrity demonstrable | Document review |
| 21.6 | Sub-processor change control | S | Notice & approval rights when sub-processors change | Contract / DPA |

## 22. Data Governance & Classification

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 22.1 | Classification & labeling | S | Honors sensitivity labels; handles tiers differently | Hands-on test |
| 22.2 | Data lineage / provenance | S | Can trace where data came from and how it transformed | Hands-on test |
| 22.3 | Residency by tier | S | Different data classes can be pinned to different locations | Config review |
| 22.4 | Stewardship & ownership model | S | Clear in-tool data ownership/accountability | Hands-on review |
| 22.5 | Catalog / metadata integration | S | Integrates with your data catalog if applicable | Integration test |

## 23. Operational Management & SRE Fit  *(Day-2 operations)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 23.1 | Infrastructure-as-Code support | S | Terraform provider / declarative config; no click-ops-only | Hands-on test |
| 23.2 | Configuration & drift management | S | Config is versionable; drift detectable | Hands-on test |
| 23.3 | Environment parity | S | Dev/test/prod behave consistently | Hands-on test |
| 23.4 | Rate limiting / throttling behavior | S | Graceful, documented throttling; no silent failures | Load test |
| 23.5 | Maintenance windows & comms | S | Predictable windows, advance notice, low disruption | Vendor policy review |
| 23.6 | API versioning & deprecation policy | S | Versioned APIs with committed deprecation notice periods | Document review |
| 23.7 | Quota & capacity management | S | Visibility into limits before you hit them | Hands-on review |

## 24. Contractual Protections  *(deeper than §15 commercial terms)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 24.1 | Right to audit / pen-test | S | Contractual right to audit vendor and/or test your instance | Contract review |
| 24.2 | SLA credits / penalties | S | Meaningful remedies when SLAs are missed | Contract review |
| 24.3 | Source-code / data escrow | S | Escrow for business-critical software; you can recover if vendor fails | Contract review |
| 24.4 | Change-of-control / assignment | G | Protections if vendor is acquired (esp. by a restricted party) | Contract review |
| 24.5 | Termination & data return/destruction | G | Defined exit, certified data return then destruction | Contract review |
| 24.6 | Cyber-liability insurance | S | Vendor carries adequate coverage | Due diligence |
| 24.7 | Account lock-out protection | S | You retain data access even in a billing/account dispute | Contract review |

## 25. Compliance Framework Mapping

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 25.1 | Mandated framework coverage | G | Maps to your binding frameworks (e.g. NIST 800-53/171, PCI-DSS, HIPAA, CMMC, FISMA, GDPR) | Compliance review |
| 25.2 | Continuous compliance monitoring | S | Ongoing compliance posture, not point-in-time only | Hands-on review |
| 25.3 | Attestation refresh cadence | S | Certifications renewed on a known schedule | Document review |
| 25.4 | Data-subject-rights handling | S | DSAR/erasure requests supportable within legal timelines | Hands-on test |

## 26. Ecosystem, Skills & Knowledge Transfer

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 26.1 | Talent availability | S | You can hire/retain people who know the product | Market check |
| 26.2 | Training & certification programs | S | Formal paths to upskill your team | Vendor review |
| 26.3 | Knowledge transfer & runbooks | S | Architecture docs, runbooks, KT to your team | Deliverable review |
| 26.4 | Partner / integration ecosystem | S | Healthy marketplace of integrations & implementation partners | Ecosystem review |
| 26.5 | Community & longevity signals | S | Active user community; not a niche dying product | Research |

## 27. POC Methodology  *(meta-criteria — keep the evaluation itself honest)*

| # | Criterion | G/S | What "pass" looks like | Verification |
|---|-----------|-----|------------------------|--------------|
| 27.1 | Scenario representativeness | G | POC scenarios reflect real, realistic use — not vendor demos | Plan review |
| 27.2 | You control the POC | S | You set the scenarios and run the tests, not just the vendor | Plan review |
| 27.3 | Real / realistic data used | S | Tested on production-like data & conditions | Plan review |
| 27.4 | Exit tested *during* the POC | S | You actually export/leave to prove portability before committing | Hands-on test |
| 27.5 | User feedback mechanism | S | Structured feedback captured from real end-users | Survey / interviews |
| 27.6 | Baselines recorded at start | G | "Before" numbers (MTTR, throughput, cost) captured up front | Evidence check |

---

# Deep Dive: §14 Data Migration (expanded)

Migration *in* (getting your existing data into the product) is the mirror image of the exit/portability criterion (§6.7) — both directions matter, and migration-in is frequently underestimated. Evaluate across the full lifecycle, not just "can it import a file."

### 14.A Pre-Migration / Assessment
- **Source data inventory** — all sources, formats, volumes, and owners identified.
- **Data quality assessment** — known issues (duplicates, malformed records, gaps) catalogued *before* migrating; garbage-in becomes garbage-in-a-new-system.
- **Data cleansing requirement** — does the product require clean data, or can it tolerate/clean on ingest?
- **Mapping complexity** — how cleanly do your fields/schema map to the target model? Unmappable fields are a red flag.

### 14.B Migration Execution
- **Bulk / initial load** — can it ingest your full historical volume in an acceptable window?
- **Transformation capability** — built-in ETL/mapping, or do you build it yourself?
- **Migration tooling** — vendor-provided tools vs. roll-your-own; quality and supportability of those tools.
- **Metadata & config migration** — not just records: permissions, roles, configurations, relationships, and history must come across too. This is the most commonly missed piece.
- **Incremental / delta sync** — during a parallel-run period, can changes in the old system sync to the new one (and vice versa)?
- **Cutover & downtime** — required downtime window; is it acceptable to the business?

### 14.C Post-Migration / Validation
- **Reconciliation & validation** — record counts, checksums, and spot-checks confirm completeness and fidelity (nothing dropped, truncated, or corrupted).
- **Referential integrity** — relationships and dependencies preserved.
- **Rollback of migration** — if migration fails or validation fails, can you cleanly revert without data loss?
- **Performance after load** — does the product still perform once loaded with *full production volume* (not just sample data)?

> **POC test to run:** migrate a realistic, representative subset (including your messiest records), then reconcile. The friction you hit at small scale multiplies at full scale.

---

# Deep Dive: §9 Scalability (expanded)

Scalability is not one number — it's behaviour across several independent axes. Test the axes that match *your* growth profile, and always against realistic (not demo) data.

### 9.A Dimensions of Scale
- **User/concurrency scale** — behaviour as simultaneous users grow to projected peak (and beyond, for headroom).
- **Data-volume scale** — performance as stored data grows to multi-year production size; does query/response time hold?
- **Throughput / transaction scale** — sustained requests/transactions per second at target rate.
- **Geographic / multi-region scale** — latency and consistency if users or data span regions.

### 9.B Scaling Behaviour
- **Horizontal vs. vertical** — can it scale out (more nodes) or only up (bigger box)? Horizontal is usually the safer long-term bet.
- **Elasticity** — scales **down** as well as up, so you're not paying for peak capacity 24/7 (ties directly to budget §16.4).
- **Auto-scaling** — automatic vs. manual intervention to add capacity.
- **Degradation curve** — does performance fall off a cliff at a threshold, or degrade gracefully? Map *where* the knee is.
- **Bottlenecks & single points** — identify the first component to saturate (DB, queue, single node) and whether it's a hard ceiling.

### 9.C Test Methodology
- **Load test** — sustained expected load; confirms it meets targets day-to-day.
- **Stress test** — push past expected peak to find the breaking point and failure mode.
- **Soak / endurance test** — sustained load over hours/days to expose memory leaks, resource exhaustion, log-disk fill.
- **Spike test** — sudden surge to confirm it absorbs bursts.

### 9.D Cost of Scale
- **Cost-per-unit at scale** — does unit cost stay flat, improve, or worsen as you grow? (A model that gets *more* expensive per unit at scale is a budget time-bomb.)
- **Resource efficiency** — infrastructure consumed per unit of work, especially relevant for on-prem/self-hosted where you pay for the footprint.

> **POC test to run:** establish a performance baseline at pilot scale, then run a stress test projecting 12–24 months of growth. Record the degradation curve and the first bottleneck — these are the numbers a governance committee will ask about.

---

# Summary Scorecard (Rollup)

| Dimension | Gate items: PASS/FAIL | Scored avg (0–5) | Weight | Weighted contribution |
|-----------|:--------------------:|:----------------:|:------:|:---------------------:|
| 1. Data Security | | | | |
| 2. Data Privacy | | | | |
| 3. Auditability | | | | |
| 4. Observability | | | | |
| 5. Observability Insights | | | | |
| 6. Tech Interoperability | | | | |
| 7. Network & Connectivity | | | | |
| 8. Functional Fit | | | | |
| 9. Performance & Scalability | | | | |
| 10. Reliability & Resilience | | | | |
| 11. Usability & Adoption | | | | |
| 12. Vendor & Support | | | | |
| 13. Implementation & Migration | | | | |
| 14. AI / ML Governance | | | | |
| 15. Legal & Compliance | | | | |
| 16. Budget & Commercial | | | | |
| 17. Risk & Governance | | | | |
| 18. Identity & Access Lifecycle | | | | |
| 19. Threat Detection & Sec Ops | | | | |
| 20. Cryptographic Assurance | | | | |
| 21. Vendor Personnel & Supply Chain | | | | |
| 22. Data Governance & Classification | | | | |
| 23. Operational Management & SRE | | | | |
| 24. Contractual Protections | | | | |
| 25. Compliance Framework Mapping | | | | |
| 26. Ecosystem, Skills & KT | | | | |
| 27. POC Methodology | | | | |
| **OVERALL** | **Any gate FAIL ⇒ overall FAIL** | | | **___%** |

---

# Recommendation & Sign-Off

- **Gate result:** ☐ All gates passed  ☐ Conditional (list conditions)  ☐ Failed (list)
- **Weighted score:** _____ %  (recommend a pre-agreed threshold, e.g. ≥ 75% to proceed)
- **Recommendation:** ☐ Go  ☐ Go with conditions  ☐ No-go
- **Key risks accepted:** _______________________________________________
- **Full-rollout requirements (effort, cost, timeline):** _______________________

| Role | Name | Decision | Date |
|------|------|----------|------|
| POC Owner | | | |
| Security / Compliance | | | |
| Technical Lead | | | |
| Budget Holder | | | |
| Final Approver | | | |
