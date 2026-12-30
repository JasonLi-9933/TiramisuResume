# PDF Export — markdown → styled HTML → PDF

Only run this step when the user said yes to a PDF. The pipeline is always the
same: render the resume markdown into a single self-contained HTML file with
embedded print CSS, then print that HTML to PDF with whatever tool the machine
has. The HTML is the product being styled; the PDF tool just prints it.

## 1. Generate the HTML

Write `resume-<company>-<role>.html` next to the markdown file. Convert the
markdown structure to semantic HTML yourself (the structure is small and known —
no converter needed):

- Name → `<h1>`, contact line → a `<p class="contact">`.
- Section headings (Summary, Work Experience, Education, Skills) → `<h2>`.
- Role headers → `<h3>` with the title/company on the left and the
  location/dates in a `<span class="meta">` pushed to the right edge (flex row).
  **Every date range on the resume is right-aligned this way** — education
  lines too (`<p class="edu">` with the same flex pattern).
- Duty lines → `<p class="duty">`, project intro lines → `<p class="project">`.
- Each category block — subtitle `<h4>`, optional project line, and its
  bullets — is wrapped in `<div class="cat">`, which indents the whole block
  under the role header so the layers read at a glance.
- Bullets → `<ul><li>`, mini-titles as `<strong>`.

Embed all CSS in a `<style>` block. Starter stylesheet — adjust to the user's
taste if they state one, otherwise use as-is:

```css
@page { size: Letter; margin: 0.65in 0.7in; }  /* A4 if the user is outside North America */
* { box-sizing: border-box; }
/* Avenir: professional but friendly (geometric-humanist); ships with macOS.
   The fallbacks keep the same warm character on other systems. */
body { font: 10.5pt/1.38 "Avenir Next", Avenir, "Nunito Sans", "Segoe UI",
       Verdana, sans-serif; color: #1a1a1a; max-width: 7.1in; margin: 0 auto; }
h1 { font-size: 21pt; font-weight: 600; margin: 0 0 2pt; letter-spacing: .5px; }
.contact { margin: 0 0 10pt; font-size: 9.5pt; color: #444; }
h2 { font-size: 11pt; text-transform: uppercase; letter-spacing: 1.2px;
     border-bottom: 1px solid #999; padding-bottom: 2pt; margin: 12pt 0 6pt; }
/* role + education rows: text left, location/dates pushed to the right edge */
h3, .edu { display: flex; justify-content: space-between; align-items: baseline; }
h3 { font-size: 11pt; margin: 9pt 0 1pt; }
.edu { margin: 0 0 3pt; }
.meta { font-weight: normal; font-size: 9.5pt; color: #444; white-space: nowrap; }
.duty { margin: 1pt 0 3pt; font-size: 10pt; color: #333; }
/* each category block sits indented under its role header */
.cat { margin-left: 14pt; }
h4 { font-size: 10.5pt; margin: 6pt 0 2pt; color: #1f3a5f; }
.project { margin: 0 0 2pt; font-size: 9.5pt; font-style: italic; color: #555; }
ul { margin: 0 0 4pt; padding-left: 16pt; }
li { margin: 0 0 2.5pt; }
a { color: inherit; text-decoration: none; }
/* keep layers together across page breaks */
h2, h3, h4, .duty, .project { break-after: avoid; }
li { break-inside: avoid; }
```

Rules the HTML must keep, whatever the styling becomes:

- **Single column, real text.** No layout tables, no images, no icons, no text
  in headers/footers — ATS parsers read PDFs too, and the layered keywords must
  survive extraction.
- Hyperlinks keep their visible text readable on paper (print the URL or a
  short form, not "click here").
- Standard section heading names, so parsers find Work Experience and Skills.

## 2. Print it to PDF

Probe for tools in this order and use the first that works:

1. **Chrome/Chromium headless** (most Macs have Chrome):
   `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=<out.pdf> <file.html>`
   (or `chromium`/`google-chrome` on PATH).
2. **weasyprint** — `weasyprint <file.html> <out.pdf>`.
3. **pandoc** with a PDF engine it reports available.
4. **npx md-to-pdf** only if Node is present and the user is fine with an npx
   download.

If nothing is available, don't install anything unprompted: give the user the
HTML file and tell them to open it in a browser and use Print → Save as PDF —
the embedded `@page` CSS makes the browser output identical.

## 3. Verify

- Open or inspect the PDF: page count (aim for 1–2 pages; if it spills a few
  lines onto a new page, tighten margins/leading or trim the weakest bullet
  with the user rather than shrinking the font below 10pt).
- Spot-check that text is selectable (e.g., `pdftotext` if present) — a
  text-extractable PDF is what proves ATS safety.
- Tell the user where both files are (the HTML stays next to the PDF so they
  can tweak styling and reprint).
