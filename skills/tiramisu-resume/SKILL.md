---
name: tiramisu-resume
description: Build a tailored, ATS-friendly resume with the Tiramisu Method — each work experience is layered under 2-3 skill-category subtitles taken from the target job description, with mini-titled, quantified bullet points beneath each. Use when the user wants to write or tailor a resume for a specific job posting, asks to optimize a resume for a JD or ATS, or mentions the Tiramisu Method.
---

# Tiramisu Resume Builder

Build a resume where each selected work experience has layers (like a tiramisu):
the role header on top, then skill-category subtitles that mirror the job
description's wording, then mini-titled bullet points as the base. The layering
makes the resume pass ATS keyword screens while staying easy for humans to scan.

**Never fabricate.** Every bullet must trace back to the user's experience bank
or to something the user stated in this conversation. When material is missing,
ask — don't invent.

## Workflow

### Step 1 — Intake

Collect these before writing anything:

1. **The job description (JD)** — pasted text, a file path, or a URL the user provides.
2. **The experience bank** — ask for the folder path (a set of markdown files,
   one per role, plus `profile.md`, in the format of the companion
   `experience-bank` skill). If the user has no bank, offer to run the
   `experience-bank` skill first, or proceed from an existing resume plus
   in-session questions.
3. **The profile** — read `profile.md` in the bank for the name, contact line,
   education, certifications, standalone skills, and any **Notes for
   tailoring** (things the user does not have or does not want claimed). If
   the file is missing or a needed field is blank, ask the user for it and
   offer to save the answer into `profile.md`. `profile.md` is not a role:
   never build a work experience from it.
4. **Which roles get the layered treatment** — usually the 1–3 most recent or
   most relevant roles. Other roles keep a plain header + 2–3 ordinary bullets.
   Propose this yourself from the bank and confirm it at the Step 2 checkpoint.

### Step 2 — JD analysis

Follow [references/jd-analysis.md](references/jd-analysis.md):

1. Extract the 3–5 most important skills the role is asking for.
2. Distill them into **3 core categories**.
3. For each category, record the JD's **exact phrasing** — subtitles must reuse
   the JD's own words so ATS keyword matching succeeds, trimmed to the part
   the bank can support.
4. **Checkpoint — stop and wait.** In one message, present the extracted
   skills, the 3 proposed categories, and which roles you propose to layer.
   If the bank already shows that a role would get only one bullet per
   category, say so here, offer plain bullets for that role as an
   alternative, and say which you'd pick (see the thin-evidence rules in
   [references/layered-structure.md](references/layered-structure.md)).
   Then end your turn. Do not write the resume file, and do not continue to
   Step 3, until the user has replied. The user may adjust categories,
   wording, or the choice of roles; their call is final.

   The only exception: the user has said up front that they want a draft
   without questions. Then proceed, and open your final reply with the
   choices you made on their behalf so they can correct them.

### Step 3 — Match bank entries to categories

For each layered role, scan the bank's entries (their skill tags, actions, and
results) and map entries to (role × category). While mapping, also track **which
project each entry belongs to** (the entry's Project/phase field): when a
category can be filled from one project, prefer that — a reviewer follows one
project's story more easily than scattered fragments. Report coverage to the
user, naming the project(s) behind each category:

- A category with 2–3 strong entries per role is ready.
- A category with thin or no coverage is a **gap**: ask the user 2–3 targeted
  questions to fill it (what did you do, with whom/what tools, what was the
  measurable outcome). Offer to save their answers back into the bank.
- If a gap stays open after asking, do not stretch the evidence to fill it:
  follow the thin-evidence rules in
  [references/layered-structure.md](references/layered-structure.md). If
  every category for a role ends up with a single bullet, offer the user
  plain bullets for that role and let them pick before building.

For each project that will anchor a category, collect a **one-line project
intro** (what the project is, for whom, at what scale) — from the bank's
Projects section if the role file has one, otherwise ask the user and offer to
save it back into the bank.

### Step 4 — Build the layered experiences

Follow [references/layered-structure.md](references/layered-structure.md). For
each layered role:

- **Header**: Job Title — Company | Location | Start – End
- **Duty line**: 1–2 lines describing what the job is (scope, ownership, scale).
- **2–3 subtitles** chosen from the 3 core categories, worded as in the JD.
- When a subtitle's bullets come from one project, an italic **project intro
  line** right under the subtitle: the project's name and a brief sketch of
  what it is, so the reviewer has context before reading the bullets.
- Under each subtitle, **2–3 bullets**, each opening with a bolded mini-title
  (e.g., **Designing:**, **Implementing:**, **Go-Live:**).

### Step 5 — Write the bullets

Follow [references/bullet-writing.md](references/bullet-writing.md). Every bullet:

1. Starts with a strong past-tense verb (present tense for the current role is fine).
2. Names who you worked with or what you used (team, stakeholders, tools, tech).
3. Ends with the achievement — aim for a number in every bullet; when the bank
   has none, ask the user once for an honest figure or range before settling
   for a qualitative outcome.
4. Bolds the 1–2 JD keywords (or headline tech) the bullet genuinely covers,
   so a skimming reviewer catches them — see the highlighting rules in
   [references/bullet-writing.md](references/bullet-writing.md).

Bullets under one subtitle must cohere: if they come from one project, order
them by phase (e.g., Planning → Go-Live → Wrap-up); if they come from different
projects, order them chronologically.

### Step 6 — Assemble and review

1. Assemble the full resume from [templates/resume-template.md](templates/resume-template.md)
   (header, summary, layered + plain experiences, education, skills). The
   header and Education come from `profile.md`.
2. Review pass — verify all of the following, fixing anything that fails:
   - No template placeholder (`{…}`) is left anywhere. A missing name, contact
     field, or degree is a question for the user, not a blank to ship.
   - Every subtitle uses the JD's wording, and every word of it is backed by a
     bullet beneath it.
   - No bank entry has been split across two bullets to reach a bullet count.
   - Every item in the Skills section appears in the bank or the profile, and
     nothing listed under the profile's Notes for tailoring is claimed.
   - Every bullet follows the verb / with-whom-or-what / outcome formula and has
     a mini-title.
   - Every number appears in the bank or was stated by the user this session,
     and most bullets end in one; any bullet without a number was asked about.
   - Each bullet bolds at most two short keyword phrases (JD wording or
     headline tech); reading only the bold text of a role sounds like the
     JD's vocabulary.
   - Bullets within each subtitle cohere (one project by phase, or chronological).
   - Every project intro line is brief, factual, and matches the bank or the
     user's words.
3. Write the final resume as a markdown file where the user asks (suggest a
   filename like `resume-<company>-<role>.md`). Remind the user to proofread.

### Step 7 — Optional PDF export

Ask the user whether they also want a polished PDF. If yes, follow
[references/pdf-export.md](references/pdf-export.md): render the markdown
through a styled HTML page and print it to PDF with whatever tool the machine
has, falling back to handing the user the HTML to print from their browser.
If no, stop after the markdown.
