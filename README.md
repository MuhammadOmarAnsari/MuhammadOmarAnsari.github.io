# muhammadomaransari.github.io

Personal portfolio for Omar Ansari. Dark, terminal-modern, no frameworks.

Live target: **https://muhammadomaransari.github.io**

## Pages

```
index.html                  home: hero, featured work, research, about, experiments, experience, contact
projects/phillm.html        PhiLLM-School case study
projects/phieng.html        PhiEng case study
projects/webfindzer.html    WebFindzer case study
resume.html                 one-page resume (print to PDF)
assets/resume.pdf           generated from resume.html
assets/xi-metric-falsifiable-framework.pdf  12-page working note (v2.2)
assets/img/xi-bifurcation.png               toy simulation plot
404.html                    not-found page
```

## Research note

The home page has a `#research` section linking to the 12-page working note.
The LaTeX source is `Desktop\3 BIG projects\xi-metric-falsifiable-framework.tex`.
The repo folder for the note and toy simulation is
`Desktop\3 BIG projects\xi-metric-sim`.

The project copy describes the work as designed by Omar and implemented with AI
coding tools. Keep that framing if you edit the copy.

The research section currently links to the GitHub profile. Once
`github.com/MuhammadOmarAnsari/xi-metric-sim` is public, change that link to the
repository URL in `index.html`.

If the note's page count changes, update the "12-page" wording in `index.html`
and `resume.html`.

## Local preview

No build step. Serve the folder over HTTP:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a public GitHub repo named exactly `MuhammadOmarAnsari.github.io`.
2. Push this folder to `main`.
3. Repo Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`.
4. Wait for the Pages build, then open https://muhammadomaransari.github.io.

No Actions workflow is required. `.nojekyll` is included.

## Placeholders to replace

Search for these before launch:

- `[School name]`, `[Board]`, `[Class 12 result]`, `[Class 10 result]` in `resume.html`
- `[Hackathon / competition]`, `[Club / leadership role]`, `[Award / certification]` in `index.html`
- The three lorem-ipsum timeline paragraphs in `index.html`

Then regenerate the PDF: serve the folder (`python -m http.server 8000`), open
`http://localhost:8000/resume.html`, and click **Save as PDF**. The page is already
styled for one A4 page.

## After publishing PhiEng packages

The site deliberately does **not** link crates.io or NuGet until the packages resolve. Once published:

1. In `index.html`, add `crates.io` / `NuGet` links to the PhiEng card and change the one-liner to mention the releases.
2. In `projects/phieng.html`, update the `Status` field and add the registry links to the `.verify` row.
3. Add a `v0.5.0` GitHub release with native binaries.

## Notes

- All content is static HTML/CSS; `assets/js/main.js` only handles the mobile menu, reveal animations, active nav, and footer year.
- Project figures are SVG diagrams generated from the project docs; the WebFindzer image is a live screenshot of webfindzer.com. The research figure is the output of the toy simulation in `xi-metric-sim`.
- Colors and type tokens live at the top of `assets/css/style.css`.
