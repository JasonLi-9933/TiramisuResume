# TiramisuResume

Open-source [Agent Skills](https://agentskills.io) for building tailored,
ATS-friendly resumes with any AI coding agent that supports the SKILL.md
standard (Claude Code, Codex CLI, Gemini CLI, Cursor, and others).

## The Tiramisu Method

Like a tiramisu, each work experience on the resume is built in layers:

```
Layer 1  Role header          Job Title — Company | Location | Dates
Layer 2  Duty line            what the job is (scope, ownership, scale)
Layer 3  Category subtitles   2–3 skill categories, in the JD's exact wording
Layer 4  Mini-titled bullets  2–3 per subtitle: verb + who/what + quantified result
```

The skill reads a job description, extracts the 3–5 skills the role really
wants, distills them into **3 core categories**, and rebuilds your selected
experiences around those categories — using the JD's own phrasing so the
resume passes ATS keyword screens while staying easy for humans to scan.

Example of one layered experience:

```markdown
## Senior Software Engineer — NorthPay | Toronto, ON | Mar 2021 – Present
Own the merchant settlement platform processing payment batches for 12,000
merchants; responsible for service design, delivery, and production operations.

### Distributed Systems
- **Designing:** Led design reviews with 2 staff engineers to re-architect the
  settlement pipeline into 6 Kafka-driven services, cutting settlement time
  from 4 hours to 25 minutes.
- **Implementing:** Built idempotent batch processing in Go with exactly-once
  semantics, eliminating ~30 duplicate-payout incidents per year.
- **Maintaining:** Run on-call at a 99.95% SLA; authored runbooks that cut
  mean time to recovery from 45 to 12 minutes.
```

See [examples/](examples/) for a full sample: JD → experience bank → resume.

## The skills

| Skill | What it does |
|---|---|
| [tiramisu-resume](skills/tiramisu-resume/SKILL.md) | JD analysis → 3 core categories → layered resume, built only from real material |
| [experience-bank](skills/experience-bank/SKILL.md) | Builds the raw material: a brag-document-style bank of accomplishments via guided interview, or imported from an existing resume |

The resume skill **never fabricates**: bullets come only from your experience
bank or what you tell it. The sample resume even demonstrates this — the JD
asks for AWS, the bank has no AWS, so the resume doesn't claim it.

## Install

With the cross-agent [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add JasonLi-9933/TiramisuResume
```

Or copy manually into your agent's skills directory:

| Agent | Global path |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Generic / project-local | `.agents/skills/` |

```bash
git clone https://github.com/JasonLi-9933/TiramisuResume.git
cp -r TiramisuResume/skills/* ~/.claude/skills/
```

## Usage

1. **Build your bank** (once, then keep it fed): ask your agent to
   *"start my experience bank"* — it interviews you role by role, or imports
   your existing resume. Keep the bank **outside any shared repo** (e.g.,
   `~/Documents/experience-bank/`); it's your private career data.
2. **Tailor a resume per application**: paste a JD and ask to
   *"build a tiramisu resume for this job"*. Confirm the 3 extracted
   categories, answer any gap-filling questions, get a markdown resume.
3. Convert the markdown to PDF/DOCX with your favorite template (pandoc,
   Typst, Word — your call).

## Repo layout

```
skills/
  tiramisu-resume/    the resume builder (SKILL.md + references + template)
  experience-bank/    the accomplishment collector (SKILL.md + entry template)
examples/
  sample-jd.md        fictional job description
  sample-bank/        fictional experience bank (2 roles)
  sample-resume.md    the resume the skill produces from the two above
```

## Roadmap

- Cover-letter skill built on the same experience bank

## License

[MIT](LICENSE)
