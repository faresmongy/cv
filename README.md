# CV - Fares Mongy

One-page CV for **Fares Mongy**, Python and backend developer.

- `cv.pdf` - the one-page PDF, the file to send or link to.
- `cv.html` - the source the PDF is generated from (A4 print CSS, no build step).

## Regenerate the PDF

```bash
google-chrome --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=cv.pdf cv.html
```

Any Chromium-based browser works: open `cv.html`, print to PDF, A4, margins default, background graphics off.

## Contents

Summary, projects (nasaq-api, FaceControl, Nasaq, class-attendance, Nuqta), skills, education, languages. No photo, no dates of birth, no invented employment: the projects are the evidence.

Last updated: December 2026.
