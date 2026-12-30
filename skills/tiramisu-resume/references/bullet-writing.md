# Bullet Writing Rules

## The formula

Every bullet has three parts, in order:

```
<Verb> ... <with whom / with what> ... <achievement, quantified>
```

1. **Verb first.** Strong, specific, past tense (present tense acceptable for
   the current role). Led, Designed, Built, Migrated, Automated, Negotiated,
   Instrumented, Coordinated — not "Responsible for", "Helped with",
   "Worked on", "Participated in".
2. **Who or what.** Name the collaborators (staff engineers, product,
   compliance, QA, a 5-person team, customers) and/or the tools and tech
   (Go, Kafka, Datadog, Terraform). This is where ATS tech keywords land
   naturally.
3. **Achievement.** What changed because of the work. Use the bank's real
   numbers: time saved, latency cut, revenue, incidents eliminated, people
   mentored, scale handled. If the bank has no number, state the qualitative
   outcome ("unblocked the EU launch") — never invent a figure.

## Mini-titles

Each bullet opens with a bolded 1–3 word mini-title ending in a colon:

```markdown
- **Implementing:** Built idempotent batch processing in Go ...
```

The mini-title names the *kind* of work. Common sets:

- Lifecycle on one system: **Designing / Implementing / Maintaining / Performance Improvement**
- Project phases: **Planning / Go-Live / Wrap-up** (or Discovery / Delivery / Handoff)
- Leadership: **Mentoring / Hiring / Process**

## Coherence within a subtitle

The 2–3 bullets under one subtitle must tell a connected story:

- **Same project** → order by phase: Planning → Go-Live → Wrap-up (or
  Designing → Implementing → Maintaining).
- **Different projects** → order chronologically, and make the mini-titles a
  parallel set so the progression is visible.
- Never mix unrelated one-offs under one subtitle just to fill space — if a
  category only has one strong bullet for a role, consider a different
  category for that role, or ask the user for more material.

## Quality bar

- One to two lines per bullet rendered (~15–28 words). Cut filler.
- No duplicated achievements across roles or subtitles, and no achievement
  split into two bullets. Action and result from one bank entry belong in the
  same bullet.
- A bullet with no outcome at all (not even a qualitative one) has not earned
  its own line. Ask the user for the outcome once; if there is none, fold the
  fact into the duty line or a neighbouring bullet.
- Each bullet should survive the interview test: the user must be able to
  talk about it for two minutes. When in doubt, ask the user before including.
