# Personal Portfolio — Kanike Vijaya Raghavendra

A responsive static portfolio built with semantic HTML, CSS, and vanilla JavaScript.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a browser, or use VS Code Live Server.
3. Edit the content directly in `index.html`; visual styles are in `styles.css`; interactions are in `script.js`.

## Before publishing — important edits
- **Resume:** Your uploaded resume is included at `assets/resume.pdf` (and the original DOCX is kept at `assets/resume.docx`). The navigation button downloads the PDF. Replace either file when your resume changes.
- **Profile photo:** Replace the `.profile-placeholder` block with an `<img>` element and add your image file. Use meaningful alt text.
- **Projects:** Add verified GitHub and live-demo URLs. The current project links are intentionally inactive because no URLs were provided.
- **Academic details:** Verify CGPA, dates, institution names, and scores before making the site public.
- **Certification:** Add credential URL and issue date for AWS Certified Cloud Practitioner if you want it displayed publicly.
- **Skills and project contributions:** Edit to accurately reflect what you personally implemented and can explain in an interview.
- **Contact:** The form uses `mailto:` and does not submit to a backend. Replace it with a secure form service or your own backend if you need server-side submissions.
- **Phone:** Not displayed because no phone number was supplied.

## Deploy
This is a static website and can be hosted on GitHub Pages, Netlify, or Vercel. No build step is required.

## Files
- `index.html` — page content and structure
- `styles.css` — responsive styling
- `script.js` — mobile navigation, resume placeholder handling, and mailto form
