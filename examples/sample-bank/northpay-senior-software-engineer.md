# Senior Software Engineer — NorthPay (Sample)

*Fictional role file demonstrating the experience-bank format.*

- **Location:** Toronto, ON
- **Dates:** Mar 2021 – Present
- **Duty summary:** Own the merchant settlement platform that processes
  payment batches for 12,000 merchants; responsible for service design,
  delivery, and production operations.

## Projects

- **Settlement 2.0:** Re-architecture of the merchant settlement pipeline from
  a cron-based monolith into Kafka-driven services, for 12,000 merchants.
- **EU expansion:** 3-phase rollout of the settlement platform to EU
  merchants, run with product, compliance, QA, and SRE.
- **Performance program:** Profiling and optimization work across the
  settlement services.

---

### Settlement pipeline re-architecture

- **Project/phase:** Settlement 2.0 — design phase
- **Timeframe:** 2021 Q3 – 2022 Q1
- **Action:** Led design reviews with 2 staff engineers to re-architect the
  settlement pipeline from a cron-based monolith into 6 Kafka-driven services.
- **Result:** End-to-end settlement time cut from 4 hours to 25 minutes.
- **Tags:** distributed-systems, kafka, architecture, system-design, go
- **Status:** complete

### Idempotent batch processing

- **Project/phase:** Settlement 2.0 — implementation phase
- **Timeframe:** 2022 Q1 – Q3
- **Action:** Built idempotent batch processing in Go with exactly-once
  semantics using Kafka transactions.
- **Result:** Eliminated roughly 30 duplicate-payout incidents per year.
- **Tags:** distributed-systems, kafka, go, reliability, data-integrity
- **Status:** complete

### On-call ownership and runbooks

- **Project/phase:** Settlement 2.0 — operations
- **Timeframe:** 2022 – present
- **Action:** Ran on-call for the settlement pipeline (99.95% SLA) and
  authored runbooks for the most common failure modes.
- **Result:** Mean time to recovery cut from 45 minutes to 12 minutes.
- **Tags:** reliability, on-call, sla, incident-response, operations
- **Status:** complete

### EU rollout — planning

- **Project/phase:** EU expansion — planning
- **Timeframe:** 2023 Q1 – Q2
- **Action:** Partnered with product and compliance to scope a 3-phase EU
  rollout, translating regulatory requirements into 40+ engineering tickets.
- **Result:** Roadmap approved on first review; engineering started on schedule.
- **Tags:** cross-team, product-collaboration, compliance, planning
- **Status:** complete

### EU rollout — launch

- **Project/phase:** EU expansion — go-live
- **Timeframe:** 2023 Q3
- **Action:** Coordinated the launch with QA and SRE across 3 time zones.
- **Result:** Shipped on schedule with zero Sev-1 incidents in the first 90 days.
- **Tags:** cross-team, qa, sre, launch, delivery
- **Status:** complete

### EU rollout — handoff

- **Project/phase:** EU expansion — wrap-up
- **Timeframe:** 2023 Q4
- **Action:** Ran the project retro and handed off ownership documentation to
  the EU team.
- **Result:** EU team onboarding time reduced from 6 weeks to 2 weeks.
- **Tags:** cross-team, documentation, knowledge-transfer
- **Status:** complete

### Serialization bottleneck hunt

- **Project/phase:** Performance program
- **Timeframe:** 2024 Q1
- **Action:** Instrumented hot paths with pprof and Datadog across the
  settlement services.
- **Result:** Identified a serialization bottleneck consuming 60% of CPU.
- **Tags:** performance, profiling, observability, datadog, go
- **Status:** complete

### Protobuf migration and connection pooling

- **Project/phase:** Performance program
- **Timeframe:** 2024 Q2 – Q3
- **Action:** Replaced JSON with Protobuf on internal service hops and added
  connection pooling, working with the platform team on rollout.
- **Result:** Throughput up 3.5× at 40% lower infrastructure cost.
- **Tags:** performance, protobuf, optimization, cost-reduction
- **Status:** complete

### Mentoring

- **Project/phase:** Ongoing
- **Timeframe:** 2022 – present
- **Action:** Mentored 3 junior engineers through structured 1:1s and design
  review shadowing.
- **Result:** Two promoted to intermediate within 18 months.
- **Tags:** mentoring, leadership, design-reviews
- **Status:** complete
