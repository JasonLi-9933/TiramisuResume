---
name: cover-letter
description: Write a concise half-page cover letter that connects the user's documented skills to a target job description — a one-sentence opening naming their top three skills, bolded qualification bullets matched to the JD's asks, and a thank-you close with contact info. Use when the user wants a cover letter for a job application, asks to pair one with a tailored resume, or asks to adapt an existing cover letter to a new JD.
---

# Cover Letter Builder

A cover letter has exactly one job: prove **"I have what you are looking for,
and I deserve more attention."** The details live in the resume, so the letter
stays short — **half a page, two-thirds at the very most** (roughly 120–200
words of body text). Every sentence that doesn't connect a qualification to the
JD gets cut.

**Never fabricate.** Every claim must trace to the user's experience bank, a
tailored resume built from it, or something the user stated this session.

## Workflow

### Step 1 — Intake

1. **The JD** — pasted text, file path, or URL; note the company name and role
   title exactly as the posting states them.
2. **The evidence** — prefer the tailored resume the `tiramisu-resume` skill
   built for this JD (its 3 core categories and matched bullets are exactly
   what the letter needs). Otherwise use the experience bank, or the user's
   answers in session.
3. **Contact info** — name plus email and/or phone, from the bank's
   `profile.md` if it exists; ask if missing.

### Step 2 — Pick the skills to claim

- With a tailored resume for this JD: reuse its 3 core categories as the
  opening's X, Y, Z and its strongest bullets as evidence.
- Without one: extract what the JD values most (repetition, position,
  specificity — see the companion skill's jd-analysis if installed) and pick
  the 3 skills the user's evidence supports best.
- Choose **3–5 qualifications** for the body bullets. Each must pair a thing
  the JD asks for (in the JD's wording) with a concrete fact the user has —
  with a number when the evidence has one.
- Show the proposed trio and bullet plan in one short message and get a
  go-ahead before drafting, unless the user asked for a draft without
  questions.

### Step 3 — Draft the fixed structure

Follow [templates/cover-letter-template.md](templates/cover-letter-template.md).
Three parts, nothing else:

1. **Opening — one sentence.**
   "I have {X}, {Y}, and {Z}, and I am interested in bringing those skills to
   {Company} as {Role Title}." X, Y, Z are the user's three strongest
   qualifications, in the JD's wording.
2. **Body — 3–5 qualification bullets.** Each bullet:
   - opens with the **bolded skill/qualification** (JD wording), then a colon;
   - followed by **one sentence** connecting what the user has to what the JD
     needs — concrete, quantified when possible, ~25 words max;
   - no bullet repeats a resume bullet verbatim; the letter points at the
     resume, it doesn't duplicate it.
3. **Closing — thank you + contact.** One or two sentences: thank the reader,
   express interest in talking further, and give the email or phone number.
   Sign off with the user's name.

### Step 4 — Review and write

Verify, fixing anything that fails:

- Body text fits half to two-thirds of a page. If over, cut the weakest
  bullet or trim sentences — never shrink the font to fit.
- The opening is a single sentence naming exactly three skills.
- Every bolded qualification uses the JD's wording and is backed by the
  resume, the bank, or the user's words this session.
- Numbers appear where the evidence has them; none are invented.
- Contact info is present and correct; no template placeholder (`{…}`) remains.

Write the letter as a markdown file (suggest
`cover-letter-<company>-<role>.md`). Remind the user to proofread.

### Step 5 — Optional PDF

Offer a PDF alongside the resume's. Follow the companion `tiramisu-resume`
skill's `references/pdf-export.md` pipeline (markdown → styled HTML → print to
PDF), with letter adjustments: same font stack, 11pt body, line-height ~1.5,
1-inch margins, no section rules — a letter, not a report. The result must sit
comfortably on one page with generous white space.
