<div align="center">
  <img src="./assets/tira.png" alt="Tira, the TiramisuResume mascot, holding a resume" width="180">

  <h1>TiramisuResume</h1>

  <p><strong>One experience bank. A tailored resume for every role.</strong></p>

  <p>Open-source Agent Skills for turning your real career experience into targeted, ATS-friendly resumes.</p>

  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent_Skills-SKILL.md-795548?style=flat-square" alt="Agent Skills standard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/JasonLi-9933/TiramisuResume?style=flat-square&color=8B5E3C" alt="MIT license"></a>
  <a href="https://github.com/JasonLi-9933/TiramisuResume/stargazers"><img src="https://img.shields.io/github/stars/JasonLi-9933/TiramisuResume?style=flat-square&color=8B5E3C" alt="GitHub stars"></a>

  <p>
    <a href="#quick-start">Quick start</a> ·
    <a href="#the-tiramisu-method">The method</a> ·
    <a href="#the-skills">Skills</a> ·
    <a href="examples/">Examples</a>
  </p>
</div>

---

## Why TiramisuResume?

TiramisuResume separates **career evidence** from application-specific resume writing.

Build a private, reusable bank of accomplishments, then turn it into a resume targeted to each job description. Instead of rewriting your career history from scratch, the agent selects relevant evidence and organizes it around the skills the employer is looking for.

- **Tailored to the role** — identifies the job's core requirements and uses its terminology where it accurately describes your experience.
- **Layered by design** — groups related accomplishments under scannable skill categories.
- **Evidence-first** — uses only the experience and achievements you supply, without inventing skills or metrics.
- **Portable** — works with AI coding agents that support the [Agent Skills](https://agentskills.io) standard, including Claude Code, Codex CLI, Gemini CLI, and Cursor.

## Quick start

### 1. Install

Install both skills with the cross-agent [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add JasonLi-9933/TiramisuResume
```

<details>
<summary>Manual installation</summary>

Clone the repository and copy the skills into your agent's skills directory:

```bash
git clone https://github.com/JasonLi-9933/TiramisuResume.git
cp -r TiramisuResume/skills/* ~/.claude/skills/
```

| Agent | Skills directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Generic / project-local | `.agents/skills/` |

Replace the destination in the command with the appropriate directory for your agent.

</details>

### 2. Build your experience bank

Ask your agent:

> Start my experience bank.

The agent interviews you about your roles, responsibilities, projects, and measurable accomplishments, or helps you import information from an existing resume.

Keep this private career data outside shared repositories, for example in `~/Documents/experience-bank/`.

### 3. Tailor a resume

Paste a job description into your agent and ask:

> Build a Tiramisu resume for this job using my experience bank.

Review the suggested skill categories, specify which experiences should use the layered format, and answer any questions about missing evidence or metrics.

The output is a Markdown resume ready to review and convert to PDF or DOCX using your preferred tool, such as Pandoc, Typst, or Word.

## The Tiramisu Method

Named after the layered dessert, the method gives each selected work experience a four-layer structure:

| Layer | Structure | Purpose |
| --- | --- | --- |
| 1 | **Role header** | Job title, company, location, and dates |
| 2 | **Duty line** | Scope, ownership, and scale |
| 3 | **Skill categories** | 2–3 job-relevant categories using the JD's terminology |
| 4 | **Mini-titled bullets** | 2–3 action-led accomplishments per category, with supported results |

The agent identifies 3–5 skills emphasized in a job description, distills them into three core categories, and maps the best matching accomplishments from your experience bank to those categories.

Only selected experiences need the layered format. Other roles can remain concise and use conventional bullets.

### A layered experience, in practice

The following is a fictional example of one skill category within a layered experience.

---

**Senior Software Engineer — NorthPay** | Toronto, ON | Mar 2021 – Present

Own the merchant settlement platform processing payment batches for 12,000 merchants; responsible for service design, delivery, and production operations.

**Distributed Systems**

- **Designing:** Led design reviews with two staff engineers to re-architect the settlement pipeline into six Kafka-driven services, reducing settlement time from four hours to 25 minutes.
- **Implementing:** Built idempotent batch processing in Go, eliminating approximately 30 duplicate-payout incidents per year.
- **Maintaining:** Operated services at a 99.95% SLA and authored runbooks that reduced mean time to recovery from 45 to 12 minutes.

---

Explore the full workflow: [sample job description](examples/sample-jd.md) → [sample experience bank](examples/sample-bank/) → [sample resume](examples/sample-resume.md).

## The skills

| Skill | Purpose |
| --- | --- |
| [`experience-bank`](skills/experience-bank/SKILL.md) | Collect and maintain a private brag-document-style bank of accomplishments through guided interviews or resume imports. |
| [`tiramisu-resume`](skills/tiramisu-resume/SKILL.md) | Analyze a job description, identify core categories, and build a targeted, layered resume from your documented experience. |

Use the experience bank once and update it as your career grows. Run the resume skill for each new application.

## No fabricated experience

A resume should reflect what you can actually support in an interview.

TiramisuResume is designed to use your experience bank and the additional information you provide as its source of truth. If a job description asks for a skill your bank does not contain, the agent should ask for clarification or leave it out rather than claim you have it.

The [sample resume](examples/sample-resume.md) demonstrates this: the sample job description asks for AWS, but the experience bank does not contain AWS experience, so the generated resume does not claim it.

JD-aligned wording can improve keyword relevance, but no resume format guarantees ATS screening success. Review every generated resume before submitting it.

## Repository structure

```text
TiramisuResume/
├── skills/
│   ├── experience-bank/     # Accomplishment collector
│   └── tiramisu-resume/     # Layered resume builder
├── examples/
│   ├── sample-jd.md
│   ├── sample-bank/
│   └── sample-resume.md
└── assets/
    └── tira.png
```

## Roadmap

- [ ] Cover-letter skill powered by the same experience bank

## Contributing

Ideas, bug reports, and improvements are welcome. Open an [issue](https://github.com/JasonLi-9933/TiramisuResume/issues) or submit a pull request.

When sharing examples, use fictional or anonymized career information.

## License

[MIT](LICENSE)
