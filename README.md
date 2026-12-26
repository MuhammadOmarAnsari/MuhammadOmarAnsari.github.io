# muhammadomaransari.github.io

Extracurricular site for Omar Ansari: quantitative finance and earth sciences,
with project and research work in machine learning and systems. Dark,
terminal-modern, no frameworks.

Live target: **https://muhammadomaransari.github.io**

## Bio and direction

Keep this copy in first person and consistent across the home page, the
"About me" notes on `papers.html` and the case studies, `resume.html`, and the
GitHub profile README:

- Schools: 12th grade at **Ryan International School, Kandivali** (11th–12th
  subjects: Physics, Chemistry, Mathematics, English, Physical Education); 10th
  grade at **Ashok Academy**.
- Intended focus: a quantitative-finance-oriented major (mathematics,
  statistics, or computational finance, depending on the college) with a minor
  or dual major in geology or earth sciences. Omar is not aiming for a
  software-engineering major.
- This is an extracurriculars site, not a college application. Do not publish
  academic results, grades, percentages, boards, GPA, or "Class of 2026"
  anywhere in the HTML or PDFs, with one exception: the 10th-grade Certificates
  of Excellence entry in Experience (five certificates: four for 90%+ in
  individual subjects and one for 90%+ overall).
- All six current projects should be represented: `momentum-exit-risk`,
  `rock-belts-to-share-prices`, `xi-metric-sim`, `PhiLLM-School`, `PhiEng`,
  and `WebFindzer`.

## Pages

```
index.html                  home: hero, featured work, research, about, experiments, experience, contact
papers.html                 technical reports and PDF downloads
projects/phillm.html        PhiLLM-School case study
projects/phieng.html        PhiEng case study
projects/webfindzer.html    WebFindzer case study
resume.html                 one-page resume (print to PDF)
assets/resume.pdf           generated from resume.html
assets/papers/phillm-technical-report.pdf         17-page technical report
assets/papers/phieng-technical-report.pdf         22-page technical report
assets/papers/xi-metric-877-technical-report.pdf  18-page technical report
assets/papers/momentum-exit-risk-technical-report.pdf          18-page technical report
assets/papers/rock-belts-to-share-prices-technical-report.pdf  37-page technical report
assets/xi-metric-falsifiable-framework.pdf        15-page working note (v2.3)
assets/img/xi-bifurcation.png                     toy simulation plot
404.html                    not-found page
```

## Technical reports

`papers.html` lists five working technical reports. They are not peer-reviewed
publications.

| Report | Pages | PDF | Source |
|---|---:|---|---|
| PhiLLM-School | 17 | `assets/papers/phillm-technical-report.pdf` | https://github.com/MuhammadOmarAnsari/phillm-paper |
| PhiEng | 22 | `assets/papers/phieng-technical-report.pdf` | https://github.com/MuhammadOmarAnsari/phi_eng/tree/main/paper |
| xi-metric-877 | 18 | `assets/papers/xi-metric-877-technical-report.pdf` | https://github.com/MuhammadOmarAnsari/xi-metric-sim/tree/main/paper |
| Momentum exits | 18 | `assets/papers/momentum-exit-risk-technical-report.pdf` | https://github.com/MuhammadOmarAnsari/momentum-exit-risk |
| From Rock Belts to Share Prices | 37 | `assets/papers/rock-belts-to-share-prices-technical-report.pdf` | https://github.com/MuhammadOmarAnsari/rock-belts-to-share-prices |

The PhiLLM and PhiEng case studies link their reports from the top action row.
The home Research section features the xi-metric working note and formal report,
then lists all five technical reports with page counts, PDF links, and source
links (`#research-reports`). After rebuilding a report, copy the new PDF into
`assets/papers/` and update the page count in `papers.html`, `index.html`,
`resume.html`, and this README.

## Research note

The home page has a `#research` section with the 15-page working note and the
18-page formal report, followed by the toy simulation figure and the list of all
five technical reports. The v2.3 note is
`assets/xi-metric-falsifiable-framework.pdf`; the formal report is
`assets/papers/xi-metric-877-technical-report.pdf`.

The LaTeX sources are in `Desktop\3 BIG projects\xi-metric-sim\paper\`:
`xi-metric-falsifiable-framework.tex` (v2.3) and
`xi-metric-877-technical-report.tex` (formal edition). The public repo is
https://github.com/MuhammadOmarAnsari/xi-metric-sim.

The project copy describes the work as designed by Omar and implemented with AI
coding tools. Keep that framing if you edit the copy.

If the page counts change, update the "15-page" and "18-page" wording in
`index.html`, `papers.html`, and `resume.html`.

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

## Regenerate the resume PDF

`resume.html` is laid out for one A4 page and lists both schools, the intended
major/minor focus, and all six current projects.

Serve the folder (`python -m http.server 8000`) and open
`http://localhost:8000/resume.html` to click **Save as PDF**, or print it with
headless Chrome from the repository root:

```bash
"C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf=assets/resume.pdf --virtual-time-budget=6000 file:///C:/Users/Omar/MuhammadOmarAnsari.github.io/resume.html
```

Check that the result is still one page and that the text extracts cleanly.

## Placeholders

No bracket placeholders or lorem-ipsum copy remain in `index.html`,
`resume.html`, or the case studies. The old school/board/result placeholders
and the sample Experience/Awards entries were removed. If new placeholder
copy is added, search for `[` and `placeholder` before publishing.

## Published packages

PhiEng 0.5.0 is published:

- **crates.io:** https://crates.io/crates/phieng (seven crates)
- **Docs.rs:** https://docs.rs/phieng
- **NuGet:** https://www.nuget.org/packages/PhiEng (eight packages)
- **GitHub release:** https://github.com/MuhammadOmarAnsari/phi_eng/releases/tag/v0.5.0

The site links both registries from the PhiEng card and case study.

## Notes

- All content is static HTML/CSS; `assets/js/main.js` only handles the mobile menu, reveal animations, active nav, and footer year.
- Project figures are SVG diagrams generated from the project docs; the WebFindzer image is a fresh screenshot of webfindzer.com's live homepage. The research figure is the output of the toy simulation in `xi-metric-sim`.
- WebFindzer copy should keep the current positioning ("Account intelligence for B2B agencies", "Find the signal. Follow the evidence.") and the fictional Northstar Logistics specimen. Billing status is paused: Razorpay USD billing is deployed and verified, but new subscriptions and standard trial activation are currently paused.
- Colors and type tokens live at the top of `assets/css/style.css`.
