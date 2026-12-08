# CLAUDE.md

Website of the Erasmus+ KA171 (International Credit Mobility) projects coordinated by
Ing. Martin Necpal, PhD., at MTF STU Trnava (Slovak University of Technology in Bratislava).
Current partner projects: University of Montenegro (Podgorica) and University of Tuzla. More may follow.

Live site: https://www.martinnecpal.aiplaces.org/erasmus/ (repository `martinnecpal/erasmus`,
`baseurl: "/erasmus"`). The domain root is Martin's separate personal site; do not touch it.

## Working with Martin
- Martin writes in Slovak; reply in Slovak. Site content is in English (partners read it).
- Keep replies short. Ask before guessing facts.
- Never invent data: project numbers, dates, names, numbers of mobilities, report content.
  Unknown values stay empty (`""`) — the site shows them as "to be added".

## Rules
- **Never publish the site.** It is published only manually by Martin
  (Actions → "Deploy Jekyll with GitHub Pages" → Run workflow). Do not run that workflow
  on `main` and do not add a `push` trigger back to `.github/workflows/jekyll-gh-pages.yml`.
- Make changes on a new branch and open a pull request; do not push to `main`.
  If the branch's PR was already merged, restart the branch from `origin/main` and open a new PR.
- The repository is public: no phone numbers, personal documents or private data in files.
- Keep `pdf-upload.html` (old test page, excluded from the build).
- Note: GitHub Pages may be set to "Deploy from a branch", which publishes every merge to `main`
  automatically. Martin was advised to switch Settings → Pages → Source to "GitHub Actions".

## Source data (Google Drive)
- Folder `Erasmus/WEB` on Martin's Google Drive (connector, read-only):
  `Podgorica/`, `Tuzla/` and one subfolder per mobility (`<who> outgoing|incomming`,
  `to Podgorica`, `from podgorica to trnava`, ...). Direction comes from the subfolder name.
  `Podgorica/erasmus_podgorica_mobility_summary.md` summarises the June 2026 mobilities.
- `Drive download_file_content` on a photo saves it under the session's `tool-results/` folder
  (the path is in the tool output); process it from there.
- Project numbers are not on Drive. Podgorica's (call 2024) was found in the Central Register of
  Contracts (crz.gov.sk, STU grant agreement); the list of approved projects is on erasmusplus.sk
  ("Výzva 2024/2025"). The EC project results site is not reachable from the container.
- PDFs there (agreements, nominations) contain personal data: use them only as a source of
  facts; never put PDFs, birth dates, passport numbers, addresses or phone numbers on the site.
- Photos: resize to max 1600 px, strip EXIF (GPS), save as `assets/img/reports/<project>-<year>-<who>-<n>.jpg`.
  Blur car number plates. Reports show them via front matter
  `photos: [{ src: /assets/img/reports/..., alt: ... }]`; order them by date taken.
- Alt texts describe the place or activity; name people only if Martin confirms who is in the photo.

## Structure (Jekyll, built by GitHub Pages / github-pages gem, Jekyll 3.10)
| What | Where |
| --- | --- |
| Coordinator, home institution, Erasmus+ links | `_data/home.yml` |
| Project (details, links, contact, mobility plan) | `_projects/<city>.md` (front matter) |
| Project description | body of `_projects/<city>.md` |
| Reports from mobilities | `_reports/<name>.md` (`project:` = project file name) |
| Layouts | `_layouts/default.html` (hero, map, nav, footer), `project.html`, `report.html` |
| Partials | `_includes/facts.html`, `links.html`, `person.html`, `val.html` |
| Styles / scripts | `assets/css/site.css`, `assets/js/main.js` (map + mobility filter) |

- New project: copy `_projects/tuzla.md`, set `order`, `city`, `lat`, `lon`. Map, menu and
  home page pick it up automatically.
- Mobility entry: `{ dir: out|in, type: Staff|PhD short|Student, who, length, when, status: done|prep|open }`.
  `out` = MTF STU → partner, `in` = partner → MTF STU.
- The stylesheet must stay `site.css`: the default Pages theme writes its own `assets/css/style.css`.
- Liquid must work in Jekyll 3.10 / Liquid 4 (github-pages gem); no plugins beyond the github-pages set.

## Checking changes
Local build works in the cloud container:
`gem install jekyll -v 3.10.0 kramdown-parser-gfm jekyll-relative-links --no-document`,
then `jekyll build -d <scratchpad>/site/erasmus`; serve `<scratchpad>/site` with
`python3 -m http.server` (pages at `/erasmus/...`) and screenshot with Playwright. For Martin's local preview: build with `--baseurl ""`, zip it, he runs
`python -m http.server 8000` in the unzipped folder.
Live check: environment "ERASMUS" allows `www.martinnecpal.aiplaces.org`.
If a local build is not possible, run the workflow on that branch (`gh workflow run jekyll-gh-pages.yml --ref <branch>`):
the **build** job shows whether Jekyll compiles; the deploy job is expected to fail on
non-`main` branches (environment protection), which is fine and does not publish anything.

## Decisions and open items
- Podgorica, first teaching visit (April 2025): text only, no photo (Martin's decision).
- Podgorica project number `2024-1-SK01-KA171-HED-000238923` comes from one source (CRZ);
  Martin may still confirm it with the STU ICM coordinator.
- Tuzla mobility plan: keep only real mobilities (Martin's decision); no planned slots.
- Podgorica: PhD students Lenghart and Beduš (June 2026, ICM2023 funds) stay in the list (13 total).
