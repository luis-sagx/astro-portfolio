# CV for Thoughtworks

## Objective and authorization
User requested an audit and two updated CV versions, Spanish and simple A2–B1 English, for the supplied Associate Developer posting; then instructed to continue using available evidence.

## Scope and constraints
Create my_cv_es.tex and my_cv_en.tex; preserve original my_cv.tex and website. User correction: Software Evolutivo 18 March–2 June 2026 (https://softwareevolutivo.com.ec/); Pinprexat 3 June–2 October 2026 (https://pinprexat.com/). Display month/year ranges. Apply Harvard-inspired sober layout with photo explicitly requested, more breathing room, three projects and three certifications. Keep confidential summaries and supported claims; simple English. Do not invent Java tasks, TDD, pair programming, results, graduation date or availability.

## Tasks
- [x] CV-1: Create both localized CVs and a separate Spanish audit with source locators and pending facts. Route: delegated direct; trigger: multiple non-trivial documents and preparation reads. Check semantic parity, LaTeX syntax, links against recorded data, and whitespace. Commit the coherent bilingual work unit.
- [x] CV-2: Apply user layout and content corrections in both CVs and audit. Route: delegated direct, multiple non-trivial documents. Use photo, readable typography/spacing, Harvard-inspired hierarchy, company links, corrected months, Lotengo as third project and exactly three courses. Check static syntax and parity; attempt compilation only if compiler available. Commit corrected work unit. Forecast about 150 changed lines; accumulated forecast below 400.
- [x] CV-3: Remove both localized `.tex` CV files and update portfolio course certificate data and localized course content. Route: delegated direct; trigger: coordinated edits across multiple non-trivial files. Excluded unrelated untracked workspace files. `bun run build` and `git diff --cached --check` passed. Work-unit commit: `2b34894` (`feat(courses): update certificate records and remove CV sources`). Branch renamed to `docs/cv-and-courses`; pushed to `origin/main`.

## Checks and delivery
TDD off (existing project note; no test suite). Runner: none. CV tasks used static document checks; CV-3 changes course data and requires a project build check if feasible.
RDD disabled/unmanaged; opt-in not enabled, gentle-ai unavailable. No native review.
Forecast: 250 authored lines for CV-1/CV-2. CV-3 adds course data changes and two file removals. Delivery strategy ask-on-risk. User authorized targeting `origin/main` and specified account `luis-sagx`; push remains pending. Branch rename target: `docs/cv-and-courses`.

## Progress
Exploration complete: original CV, supplied local PDF, src/i18n/es.ts, src/data/constants/{experience,projects,courses,contact-info}.data.ts and earlier Pinprexat task evidence. No TeX compiler found (xelatex, lualatex, pdflatex, tectonic, latexmk).
Initial full document saved to Engram observation #70; final mirror updated after verification. Locator: odd/tasks/thoughtworks-cv.md.

## Next step
CV-1 completed in commit 680b3e4 (docs(cv): add Spanish and English developer resumes). Both versions checked against local sources and for semantic parity; static brace/environment checks, five bullets and nine matching links passed. git diff --cached --check passed. Actual work-unit count: 197 added lines. No automated tests applicable; no website build run because site unchanged. PDF compilation and visual pagination remain unavailable: no TeX compiler installed. Online destination verification skipped; URLs checked against recorded local data only. RDD disabled/unmanaged. Next: compile with XeLaTeX or LuaLaTeX where EB Garamond is installed and confirm the facts in cv_revision.md before sending.

## CV-2 verification
Commit fea2606: 144 authored changed lines (photo binary excluded); accumulated feature count approximately 347 including tracking. Static checks passed for balanced braces/environments, both month ranges, company URLs, photo reference/existence, exactly three project links and three credentials, identical 12 links across languages, 11pt and no negative spacing. git diff --cached --check passed. Harvard official template consulted; photo included as user adaptation. PDF compilation, pagination and visual verification remain unavailable without TeX; no claim of verified page count. Original CV and website preserved. Next: compile and inspect PDF layout.

## CV-3 verification
Commit `2b34894`: removed both `.tex` sources and updated course certificate URLs, course metadata and localized course ids/content. `bun run build` passed (3 static pages generated); `git diff --cached --check` passed. The unrelated `.codegraph/`, `DESIGN.md`, and `skills-lock.json` files remain untracked and excluded. User authorized `origin/main` and the `luis-sagx` GitHub account. Push succeeded: `2308f3c..49081a4 HEAD -> main`. Engram mirror unavailable in this runtime; local task document is current and mirror remains pending. No further implementation step remains.
