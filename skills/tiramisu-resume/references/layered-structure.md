# The Tiramisu Layered Structure

Each selected work experience is a stack of layers:

```
Layer 1  Role header        Job Title — Company | Location | Dates
Layer 2  Duty line          1–2 lines: what the job is (scope, ownership, scale)
Layer 3  Category subtitle  one of the 3 core categories, in the JD's wording
Layer 3b Project intro      optional 1 italic line: the project behind the
         bullets — name + what it is, for whom, at what scale
Layer 4  Mini-titled bullets  2–3 bullets under each subtitle
         (layers 3–4 repeat 2–3 times per role)
```

## Rules

- **2–3 subtitles per layered role.** Pick the categories (of the 3 core ones)
  that this role can genuinely support with 2–3 bullets each. Different roles
  may use different subsets; across the whole resume all 3 categories should
  appear at least once.
- **Subtitle wording = JD wording**, trimmed to what the bullets beneath it
  support. See `jd-analysis.md`.
- **Thin evidence: shrink the structure, don't stretch the evidence.** One
  bank entry is one bullet — never split a single accomplishment into two
  bullets (e.g., "did the interviews" and "the interviews changed the
  roadmap") to reach the 2–3 count. When a category has only one supported
  bullet for a role and the user has nothing to add, pick one, in this order:
  1. use a different core category for that role;
  2. keep the subtitle with a single strong bullet;
  3. drop the layering for that role and use plain bullets.
  A two-subtitle role with solid bullets beats a three-subtitle role padded
  with weak ones.
- **Every category thin: offer plain bullets.** When each category would get
  only one bullet for a role, subtitles add height without adding structure.
  Don't decide silently. Show the user both options — layered with one bullet
  per subtitle, or the same bullets as a plain list (mini-titles optional) —
  say which you'd pick and why, and let them choose.
- **Duty line is context, not achievement.** It answers "what do you do here?"
  (platform owned, users served, scale). Achievements live in the bullets.
- **Project intro line (optional, recommended when it fits).** When all bullets
  under one subtitle come from a single project, open with one italic line:
  `*Project — <name>: <what it is, for whom, at what scale>.*` It gives the
  reviewer the project's context before the bullets make claims about it. Keep
  it to one line, factual, no achievements (those live in the bullets). Skip it
  when the subtitle's bullets span multiple projects — there, the mini-titles or
  the bullets themselves can name a project where it helps. Never let project
  intro lines crowd the resume: one per subtitle at most, and only where the
  project's nature isn't obvious from the duty line.
- **Mini-titles name the kind of work**: Designing, Implementing, Maintaining,
  Performance Improvement, Planning, Go-Live, Wrap-up, Mentoring, Migration…
  Keep them to 1–3 words, bolded, ending with a colon. Within one subtitle,
  mini-titles should read as a coherent set (see `bullet-writing.md`).
- **Non-layered roles** keep just Layer 1 + 2–3 plain bullets (no duty line or
  subtitles needed). Older or less relevant roles can even be a header alone.

## Worked example

JD asks for: *"design and operate distributed systems"*, *"cross-functional
collaboration with product and QA"*, *"drive performance and reliability
improvements"*.

```markdown
## Senior Software Engineer — Acme Payments | Toronto, ON | Mar 2022 – Present
Own the merchant settlement platform processing payment batches for 12k
merchants; responsible for service design, delivery, and production operations.

### Distributed Systems
- **Designing:** Led design reviews with 2 staff engineers to re-architect the
  settlement pipeline from a cron-based monolith into 6 **Kafka**-driven
  services, cutting end-to-end settlement time from 4h to 25min.
- **Implementing:** Built idempotent batch processing in **Go** with
  **exactly-once semantics**, eliminating ~30 duplicate-payout
  incidents per year.
- **Maintaining:** Ran on-call for the pipeline (**99.95% SLA**) and authored
  runbooks that cut mean time to recovery from 45min to 12min.

### Cross-Functional Collaboration
*Project — EU Settlement Rollout: extending the settlement platform to EU
merchants under PSD2, spanning product, compliance, QA, and SRE.*
- **Planning:** Partnered with **product** and compliance to scope a 3-phase
  EU rollout, translating regulatory requirements into 40+ engineering tickets.
- **Go-Live:** Coordinated launch with **QA** and SRE across 3 time zones;
  shipped on schedule with zero Sev-1 incidents in the first 90 days.
- **Wrap-up:** Ran the retro and handed off ownership docs to the EU team,
  reducing their onboarding time from 6 weeks to 2.

### Performance and Reliability Improvements
- **Profiling:** Instrumented hot paths with **pprof** and **Datadog**,
  identifying a serialization bottleneck consuming 60% of CPU.
- **Optimizing:** Replaced JSON with **Protobuf** on internal service hops and
  added connection pooling, raising throughput 3.5× at 40% lower infra cost.
```

What the example demonstrates:

- Subtitles are the 3 core categories in the JD's own words.
- "Distributed Systems" groups bullets by kind of work on one system
  (Designing → Implementing → Maintaining).
- "Cross-Functional Collaboration" groups one project's bullets by phase
  (Planning → Go-Live → Wrap-up), opened by a one-line project intro that tells
  the reviewer what the EU Settlement Rollout actually is before the bullets
  make claims about it.
- Every bullet: verb first, names collaborators/tools, ends with a number.
- One or two keywords per bullet are bolded (Kafka, Go, QA…) so a skim of the
  bold text alone reads like the JD's vocabulary; the Wrap-up bullet shows the
  bolding is never forced where no keyword fits.
