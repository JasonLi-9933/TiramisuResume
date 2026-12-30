# Alex Chen (Sample Output)

Toronto, ON · alex.chen@example.com · (555) 010-0100 · linkedin.com/in/alexchen-example

*Fictional resume produced by the tiramisu-resume skill from
[sample-jd.md](sample-jd.md) and [sample-bank/](sample-bank/). Note that the
header and Education come from the bank's `profile.md`, every number traces to
a bank entry, the subtitles reuse the JD's wording, the italic project lines
come from each role file's Projects section, and the Skills section omits AWS
— the JD asks for it, but the bank has no evidence, so the skill does not
claim it.*

## Summary

Senior backend engineer with 8+ years designing and operating distributed
systems in Go and Java. Re-architected a payment settlement platform serving
12,000 merchants, cutting end-to-end settlement time from 4 hours to 25
minutes while running it at a 99.95% SLA.

## Work Experience

## Senior Software Engineer — NorthPay | Toronto, ON | Mar 2021 – Present

Own the merchant settlement platform processing payment batches for 12,000
merchants; responsible for service design, delivery, and production operations.

### Distributed Systems
*Project — Settlement 2.0: re-architecture of the merchant settlement pipeline
from a cron-based monolith into Kafka-driven services, for 12,000 merchants.*
- **Designing:** Led design reviews with 2 staff engineers to re-architect the
  settlement pipeline from a cron-based monolith into 6 Kafka-driven services,
  cutting end-to-end settlement time from 4 hours to 25 minutes.
- **Implementing:** Built idempotent batch processing in Go with exactly-once
  semantics using Kafka transactions, eliminating ~30 duplicate-payout
  incidents per year.
- **Maintaining:** Run on-call for the pipeline (99.95% SLA) and authored
  runbooks that cut mean time to recovery from 45 to 12 minutes.

### Cross-Functional Collaboration
*Project — EU expansion: 3-phase rollout of the settlement platform to EU
merchants, run with product, compliance, QA, and SRE.*
- **Planning:** Partnered with product and compliance to scope a 3-phase EU
  rollout, translating regulatory requirements into 40+ engineering tickets.
- **Go-Live:** Coordinated the launch with QA and SRE across 3 time zones,
  shipping on schedule with zero Sev-1 incidents in the first 90 days.
- **Wrap-up:** Ran the retro and handed off ownership docs to the EU team,
  reducing their onboarding time from 6 weeks to 2.

### Performance and Reliability Improvements
- **Profiling:** Instrumented hot paths with pprof and Datadog, identifying a
  serialization bottleneck consuming 60% of CPU.
- **Optimizing:** Replaced JSON with Protobuf on internal service hops and
  added connection pooling with the platform team, raising throughput 3.5× at
  40% lower infrastructure cost.

## Software Engineer — CloudWorks | Vancouver, BC | Jun 2017 – Feb 2021
- Designed and built REST APIs in Java/Spring syncing orders with 5
  third-party e-commerce platforms, driving 25% of new customer signups.
- Migrated the primary datastore from MySQL to PostgreSQL with the data and
  support teams via dual-write cutover: zero data loss, under 10 minutes of
  downtime, and p95 query latency down 35%.
- Rebuilt the Jenkins CI pipeline with parallelized test stages, cutting build
  time from 40 to 12 minutes for a 15-engineer team.

## Education

**B.Sc., Computer Science** — University of Example | 2017

## Skills

**Distributed Systems:** Kafka, event streaming, exactly-once processing, Go, Java/Spring
**Performance & Reliability:** pprof, Datadog, Protobuf, SLAs, incident response, on-call
**Data & Tooling:** PostgreSQL, MySQL, Jenkins, CI/CD
