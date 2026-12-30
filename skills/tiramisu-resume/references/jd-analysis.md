# JD Analysis — extracting the 3 core categories

The goal: turn a job description into **3 core skill categories** that will
become the subtitles inside each layered work experience, using the JD's own
words so the resume passes ATS keyword screens.

## 1. Extract 3–5 important skills

Read the whole JD, then rank what the role actually values. Signals, strongest
first:

1. **Repetition** — a skill mentioned in the title, summary, AND requirements
   matters most.
2. **Position** — requirements listed first usually matter more than those
   listed last; "must have" beats "nice to have".
3. **Specificity** — "design and operate distributed systems" is a real
   requirement; "team player" is filler unless the JD dwells on it.
4. **Responsibilities over qualifications** — what you'll *do* daily reveals
   more than the credential list.

Write down 3–5 skills, each with the JD's exact phrase and where it appeared.

## 2. Distill into 3 core categories

Merge the 3–5 skills into 3 categories:

- Combine overlapping skills ("Kubernetes", "CI/CD", "infrastructure as code"
  → the JD's own umbrella phrase, e.g., "Cloud Infrastructure & DevOps").
- Each category must be substantial enough to support 2–3 bullets per role.
- Prefer one technical-core category, one delivery/architecture category, and
  one collaboration/leadership category when the JD supports that split — most
  JDs do, and it gives the resume range. But follow the JD, not the pattern.

## 3. Keep the JD's wording (ATS rules)

- Subtitle text must reuse the JD's exact noun phrases: if the JD says
  "Cross-Functional Collaboration", do not write "Teamwork".
- Keep the JD's spelling and form: "CI/CD" not "continuous integration" if
  that's what the JD prints (mention the long form once in a bullet if useful).
- Mirror important acronyms both ways when space allows: "Service Level
  Agreements (SLAs)".
- Never keyword-stuff: each keyword must sit inside a truthful bullet.
- **Trim the phrase to what the evidence supports.** A subtitle is a claim.
  If the JD says "customer and market research" and the bank only holds
  customer interviews, the subtitle is "Customer Research", not the full
  phrase. The trimmed phrase still matches the keyword; the unsupported half
  would be a claim the user cannot back up in an interview. The same goes for
  the Skills section.

## 4. Confirm with the user

Before building, show:

```
Extracted skills (JD wording, ranked):
1. "design and operate distributed systems"   (title + responsibilities)
2. "drive performance and reliability improvements" (responsibilities)
3. "cross-functional collaboration with product and QA" (requirements)
4. "mentoring junior engineers" (nice-to-have)

Proposed 3 core categories:
A. Distributed Systems
B. Performance and Reliability Improvements
C. Cross-Functional Collaboration
```

Also list which roles you propose to layer and which stay plain.

Ask the user to approve, reword, or swap categories and roles, then stop and
wait for the reply before building anything. Their call is final — they know
the company and role context better than the JD text shows.
