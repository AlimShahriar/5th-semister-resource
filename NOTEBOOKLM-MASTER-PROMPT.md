# NotebookLM Master Prompt — IIUC Course Research Library

Repository: https://github.com/AlimShahriar/5th-semister-resource

## Scope
Include branches `archi`, `compiler`, `drive`, `mdp`, `micro`, `os`, `sad`, and `ured`. Exclude `tools` (AI tools) and `econ` (economics). The `main` branch is empty.

Use the companion `SOURCE-INVENTORY.md` and `WORKFLOW-BLUEPRINTS.md` as navigation documents only. The original course files are the evidence. Add the relevant PDFs, PPTX, DOCX and text files as notebook sources. If a file cannot be imported, list it as inaccessible. Never claim to have read it.

## Phase 1: audit every branch
For each included branch:
1. Identify course code, official title, semester and syllabus version from authoritative sources.
2. Categorize files as syllabus, lecture notes, slides, suggestions, previous questions, solutions, or miscellaneous.
3. Identify duplicates and conflicting versions.
4. Extract syllabus units/stanzas and map each topic to exact files and printed pages/slides.
5. Mark every source fully inspected, partially inspected, or inaccessible.

Important: `ured` contains URED-3503 resources. `mdp` contains MDP-3503 materials and duplicated `drive/mid/` files. Do not merge URED and MDP materials until course-code equivalence is confirmed by an official syllabus or instructor document. Do not count duplicated drive files as MDP resources.

## Phase 2: separate subject reports
Create one report for each:
- Microprocessor / Microcontrollers — `micro`
- Operating Systems — `os`
- Electrical Drives and Instrumentation — `drive`
- URED-3503 — `ured`
- Computer Architecture — `archi`
- Systems Analysis and Design — `sad`
- Compiler Design — `compiler`
- MDP-3503 — `mdp`

Each report must include:
- Verified course identity and syllabus version.
- Syllabus map with topic-to-source mapping and missing coverage.
- Plain-language explanations and worked examples.
- Diagrams or precise diagram instructions.
- Formula sheet with units, assumptions and worked examples where relevant.
- Previous-question table with session, exact wording, printed marks, filename and page.
- Recurrence counts only if actual papers have been inspected and counted. Otherwise write "not established".
- Generated practice questions, clearly separated from actual exam questions.
- Flashcards, quizzes, answer keys, revision checklist and error-log template.
- Supplementary textbooks, official documentation, lectures, GitHub repositories and relevant community discussions.

## Evidence rules
Never invent question text, marks, page/slide numbers, syllabus topics, citations or recurrence counts. Teacher suggestions are not the official syllabus. If a scanned page cannot be read, mark it for visual inspection. Cite every material claim to its exact file and printed page/slide. Explain conflicts between sources. Separate verified facts, inferences and unresolved questions.

## Final deliverables
1. A master index comparing all eight subjects.
2. Eight separate subject reports.
3. A source-gap report listing inaccessible files and missing syllabus coverage.
4. A reusable workflow checklist.
5. Next actions based on verified gaps, not guessed exam predictions.

Start with the source audit and syllabus map. Do not generate generic notes before inspecting the sources.
