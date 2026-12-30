---
name: experience-bank
description: Build and maintain a personal experience bank — a brag-document-style folder of markdown files recording work accomplishments with actions, collaborators, tools, and quantified results. Use when the user wants to record accomplishments or wins, start or update a brag document or experience bank, or import an existing resume or LinkedIn profile into structured entries for later resume tailoring.
---

# Experience Bank

Maintain a folder of markdown files — one per role — that records the user's
accomplishments in a structured, reusable form. This bank is the raw material
the `tiramisu-resume` skill draws on when tailoring a resume to a job
description. A well-fed bank means better bullets and no fabrication.

**The bank is private data.** It lives wherever the user chooses — suggest
`~/Documents/experience-bank/` — and must never be placed inside a public or
shared repository.

## Setup

1. Ask where the bank lives (or should live). Create the folder if new.
2. One file per role, named `{company}-{title}.md` (e.g., `acme-senior-swe.md`),
   following [templates/role-template.md](templates/role-template.md).
3. If files exist, read them first so you extend rather than duplicate.

## Mode 1 — Interview (build or extend the bank)

For each role or project the user wants to record, ask in small batches (2–3
questions at a time, not a wall of questions):

1. **Frame the role** (once per file): title, company, location, dates, and a
   one-line answer to "what is this job?" (scope, ownership, scale). As projects
   come up in the entries, also fill the file's **Projects** section: one line
   per project saying what it is, for whom, at what scale — resume tailoring
   reuses these lines as project intros.
2. **Harvest accomplishments.** For each one, get the three parts:
   - **What** did you do? (the action, the project, the phase)
   - **How** — with whom (team, stakeholders) and with what (tools, tech)?
   - **Outcome** — what changed, with numbers where possible: time, money,
     scale, incidents, latency, people. Push gently for numbers: "roughly how
     much faster?", "how many users/requests/merchants?". An honest estimate
     ("~30/yr") beats a blank; no number at all beats an invented one.
3. **Tag it.** Suggest 3–6 skill tags per entry (e.g., `distributed-systems`,
   `kafka`, `cross-team`, `performance`). Tags power JD matching later —
   include both technology names and skill phrases recruiters use.
4. Write or update the role file after each role, show the user, and adjust.

Good prompts for surfacing forgotten material: "What are you proudest of in
that role?", "What broke and how did you fix it?", "What did you build that's
still in use?", "What would have gone wrong if you hadn't been there?",
"Did you mentor anyone, run a process, or own an on-call rotation?"

## Mode 2 — Import (from an existing resume or LinkedIn)

1. Take the user's existing resume / LinkedIn export (pasted or a file).
2. Create one role file per position, filling the metadata from the document.
3. Decompose each existing bullet into an entry: split out action,
   collaborators/tools, and result into the template's fields.
4. Mark every entry missing a quantified outcome or collaborators/tools with
   `status: needs-enrichment`.
5. Offer a short interview pass (Mode 1 questions) over the flagged entries to
   fill the gaps; remove the flag once an entry is complete.

## Maintenance

When the user drops by with a fresh win ("just shipped X"), append a dated
entry to the right role file immediately — capturing accomplishments while the
numbers are fresh is the whole point of a brag document. Suggest a quick
enrichment interview whenever `needs-enrichment` entries accumulate.
