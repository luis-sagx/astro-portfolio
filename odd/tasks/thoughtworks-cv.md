# CV for Thoughtworks

## Objective and authorization
User requested an audit and two updated CV versions, Spanish and simple A2–B1 English, for the supplied Associate Developer posting; then instructed to continue using available evidence.

## Scope and constraints
Create my_cv_es.tex and my_cv_en.tex; preserve original my_cv.tex and website. Use portfolio evidence for Pinprexat (June–October 2026), confidentiality-safe summaries, relevant projects and course credentials. Software Evolutivo start month conflicts: use year only. Do not invent Java tasks, TDD, pair programming, results, graduation date or availability. Preserve declared English level; requested writing level is not an assessment.

## Tasks
- [ ] CV-1: Create both localized CVs and a separate Spanish audit with source locators and pending facts. Route: delegated direct; trigger: multiple non-trivial documents and preparation reads. Check semantic parity, LaTeX syntax, links against recorded data, and whitespace. Commit the coherent bilingual work unit.

## Checks and delivery
TDD off: document-only work; project has no test suite. Runner: none. Functional check: compile with XeLaTeX if available; otherwise explicitly report unavailable PDF/render verification and perform static checks. No website build needed because website is unchanged.
RDD disabled/unmanaged; opt-in not enabled, gentle-ai unavailable. No native review.
Forecast: 250 authored lines; delivery strategy ask-on-risk, below 400. Feature branch docs/thoughtworks-cv. No push, PR or remote operations.

## Progress
Exploration complete: original CV, supplied local PDF, src/i18n/es.ts, src/data/constants/{experience,projects,courses,contact-info}.data.ts and earlier Pinprexat task evidence. No TeX compiler found (xelatex, lualatex, pdflatex, tectonic, latexmk).
Engram mirror pending.

## Next step
Delegate documents, check factual consistency and static syntax, commit and record evidence. PDF compilation remains unavailable unless a compiler becomes available.
