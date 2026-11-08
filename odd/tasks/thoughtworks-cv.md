# CV for Thoughtworks

## Objective and authorization
User requested an audit and two updated CV versions, Spanish and simple A2–B1 English, for the supplied Associate Developer posting; then instructed to continue using available evidence.

## Scope and constraints
Create my_cv_es.tex and my_cv_en.tex; preserve original my_cv.tex and website. User correction: Software Evolutivo 18 March–2 June 2026 (https://softwareevolutivo.com.ec/); Pinprexat 3 June–2 October 2026 (https://pinprexat.com/). Display month/year ranges. Apply Harvard-inspired sober layout with photo explicitly requested, more breathing room, three projects and three certifications. Keep confidential summaries and supported claims; simple English. Do not invent Java tasks, TDD, pair programming, results, graduation date or availability.

## Tasks
- [x] CV-1: Create both localized CVs and a separate Spanish audit with source locators and pending facts. Route: delegated direct; trigger: multiple non-trivial documents and preparation reads. Check semantic parity, LaTeX syntax, links against recorded data, and whitespace. Commit the coherent bilingual work unit.
- [ ] CV-2: Apply user layout and content corrections in both CVs and audit. Route: delegated direct, multiple non-trivial documents. Use photo, readable typography/spacing, Harvard-inspired hierarchy, company links, corrected months, Lotengo as third project and exactly three courses. Check static syntax and parity; attempt compilation only if compiler available. Commit corrected work unit. Forecast about 150 changed lines; accumulated forecast below 400.

## Checks and delivery
TDD off: document-only work; project has no test suite. Runner: none. Functional check: compile with XeLaTeX if available; otherwise explicitly report unavailable PDF/render verification and perform static checks. No website build needed because website is unchanged.
RDD disabled/unmanaged; opt-in not enabled, gentle-ai unavailable. No native review.
Forecast: 250 authored lines; delivery strategy ask-on-risk, below 400. Feature branch docs/thoughtworks-cv. No push, PR or remote operations.

## Progress
Exploration complete: original CV, supplied local PDF, src/i18n/es.ts, src/data/constants/{experience,projects,courses,contact-info}.data.ts and earlier Pinprexat task evidence. No TeX compiler found (xelatex, lualatex, pdflatex, tectonic, latexmk).
Initial full document saved to Engram observation #70; final mirror updated after verification. Locator: odd/tasks/thoughtworks-cv.md.

## Next step
CV-1 completed in commit 680b3e4 (docs(cv): add Spanish and English developer resumes). Both versions checked against local sources and for semantic parity; static brace/environment checks, five bullets and nine matching links passed. git diff --cached --check passed. Actual work-unit count: 197 added lines. No automated tests applicable; no website build run because site unchanged. PDF compilation and visual pagination remain unavailable: no TeX compiler installed. Online destination verification skipped; URLs checked against recorded local data only. RDD disabled/unmanaged. Next: compile with XeLaTeX or LuaLaTeX where EB Garamond is installed and confirm the facts in cv_revision.md before sending.
