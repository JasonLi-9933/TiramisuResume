---
name: experience-bank
description: Build and maintain a personal experience bank — a brag-document-style folder of markdown files recording work accomplishments with actions, collaborators, tools, and quantified results. Use when the user wants to record accomplishments or wins, start or update a brag document or experience bank, or import an existing resume or LinkedIn profile into structured entries for later resume tailoring.
---

# Experience Bank

Maintain a folder of markdown files — one per role, plus one `profile.md` —
that records the user's accomplishments in a structured, reusable form. This bank is the raw material
the `tiramisu-resume` skill draws on when tailoring a resume to a job
description. A well-fed bank means better bullets and no fabrication.

**The bank is private data.** It lives wherever the user chooses — suggest
`~/Documents/experience-bank/` — and must never be placed inside a public or
shared repository.

## Setup

1. Ask where the bank lives (or should live). Create the folder if new.
2. One file per role, named `{company}-{title}.md` (e.g., `acme-senior-swe.md`),
   following [templates/role-template.md](templates/role-template.md).
3. One `profile.md` for everything a resume needs that does not belong to a
   single role — name, contact details, links, education, certifications,
   standalone skills — following
   [templates/profile-template.md](templates/profile-template.md). Without it,
   a tailored resume has no header or Education section, so create it the
   first time the bank is set up and ask for whatever is missing.
4. If files exist, read them first so you extend rather than duplicate.

## Mode 1 — Interview (build or extend the bank)

If `profile.md` does not exist yet, start with it: ask for name, location,
email, phone, links, and education in one short batch, then write the file.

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
2. Create or update `profile.md` from the document's header, Education,
   Certifications, and Skills sections. Ask for any contact field the document
   lacks instead of leaving it out silently.
3. Create one role file per position, filling the metadata from the document.
4. Decompose each existing bullet into an entry: split out action,
   collaborators/tools, and result into the template's fields.
5. **Copy numbers exactly as the source states them.** Do not add figures you
   computed yourself (percentage lifts, totals, annualized values) and do not
   add tags for tools or skills the source gives no evidence of (e.g., `seo`
   for "managed the blog"). The bank is the source of
   truth for later resumes, so anything written here will be treated as
   something the user said. If a derived figure would help, propose it and
   record it only after the user confirms.
6. Mark every entry missing a quantified outcome or collaborators/tools with
   `status: needs-enrichment`.
7. Offer a short interview pass (Mode 1 questions) over the flagged entries to
   fill the gaps; remove the flag once an entry is complete.

## Maintenance

When the user drops by with a fresh win ("just shipped X"), append a dated
entry to the right role file immediately — capturing accomplishments while the
numbers are fresh is the whole point of a brag document. Suggest a quick
enrichment interview whenever `needs-enrichment` entries accumulate.

When the user mentions something they do not have or do not want claimed
("I've never used Salesforce"), record it under **Notes for tailoring** in
`profile.md` so later resumes respect it.
