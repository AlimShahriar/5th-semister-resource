# Course research workflow blueprints

This document consolidates the existing Notion workflow conventions and applies a consistent, evidence-first process to the included GitHub branches. It is a workflow guide, not a claim that every source file has already been analyzed.

## Existing Notion material

### Microprocessor — CSE-3523
- Preparation page: https://app.notion.com/p/437c8736a2e281b2b8bcc627c19bc537
- Workflow: audit and rank sources: https://app.notion.com/p/438c8736a2e281ce868eed3d0b39f225
- Workflow: learn a concept and draw its diagram: https://app.notion.com/p/438c8736a2e28103a2e8f64a9e4e7b60
- Workflow: solve past questions and verify answers: https://app.notion.com/p/438c8736a2e2818f9925ff97e08b3ee7
- Workflow: build flashcards and a timed mock: https://app.notion.com/p/438c8736a2e28142bd9cc06744d4d5b3

### Operating Systems — CSE-3631
- Preparation page: https://app.notion.com/p/438c8736a2e281ff9708d0049b6f0733
- Source branch: https://github.com/AlimShahriar/5th-semister-resource/tree/os
- No separate OS-titled workflow page was found in the current Notion search. Use the common workflow below and the OS preparation page's chapter map and reference map.

### Electrical Drives and Instrumentation — EEE-2421
- Preparation page: https://app.notion.com/p/438c8736a2e28116a7f2e5eb150e1002
- Source branch: https://github.com/AlimShahriar/5th-semister-resource/tree/drive
- No separate Drives-titled workflow page was found in the current Notion search. Use the common workflow below, with a numerical/formula validation stage.

### URED-3503 / MDP
- Preparation page: https://app.notion.com/p/438c8736a2e2813187caf1ba41999216
- Source branch: https://github.com/AlimShahriar/5th-semister-resource/tree/ured
- Course identity recorded in Notion: URED-3503, Introduction to Political Thoughts and Social Behavior, Morality Development Program. The repository also has an `mdp` branch with MDP-3503 material. Do not silently merge the two source sets; verify course-code equivalence from the official outline/instructor material first.

### Computer Architecture — CSE-3521
- Preparation page: https://app.notion.com/p/438c8736a2e2814c8b2edcca2649292b
- Knowledge map and roadmap: https://app.notion.com/p/438c8736a2e281b7ab69ddf5b73dcc89
- Existing Architecture workflow pages are linked from Notion search and cover syllabus audit, datapath tracing, pipeline hazards, cache/virtual-memory problems, I/O comparison, and past-paper error review.
- Source branch: https://github.com/AlimShahriar/5th-semister-resource/tree/archi

### Systems Analysis and Design — CSE-3529
- Preparation page: https://app.notion.com/p/438c8736a2e281d98fc8eb937504ef60
- Source branch: https://github.com/AlimShahriar/5th-semister-resource/tree/sad
- No separate SAD-titled workflow page was found in the current Notion search. Use the common workflow, emphasizing DFD construction, feasibility calculations, decision logic, testing, and implementation comparisons.

### Compiler Design — CSE-3527
- No dedicated Compiler preparation page was found in the current Notion search.
- Source branch: https://github.com/AlimShahriar/5th-semister-resource/tree/compiler
- Start with syllabus verification, then map each syllabus unit to notes, class lectures, suggestions, and actual past questions. Do not invent topic priorities until those files are inspected.

### MDP branch
- Source branch: https://github.com/AlimShahriar/5th-semister-resource/tree/mdp
- Contains MDP-3503 syllabus and previous-question/solution files. It also contains duplicated `drive/mid/` resources; exclude those duplicates from MDP analysis.

## Common source-to-learning workflow

1. **Inventory** — list every file by branch, folder, type, and likely role (syllabus, lecture note, slide, suggestion, past paper, solution, image).
2. **Identify the official outline** — extract course code, title, semester, units/stanzas, outcomes, assessment and date/version. Prefer current instructor-issued coverage; compare with the official IIUC outline.
3. **Build a source map** — map each syllabus item to the exact file and page/slide. Mark missing coverage.
4. **Audit exam evidence** — read actual past papers. Preserve session, exact wording, marks, and page. Calculate recurrence only from papers actually inspected.
5. **Explain concepts** — definition, purpose, mechanism, worked example, diagram, assumptions, common mistakes and related topics.
6. **Practice** — numerical/problem set where appropriate, short-answer questions, MCQs, and source-checked answer keys.
7. **Recall** — flashcards with concise answers; include diagram labels, formulas, definitions and comparisons.
8. **Assess** — timed mock using real questions and printed marks; score by topic and classify errors.
9. **Revise** — prioritize errors and syllabus gaps; retain a dated revision log.
10. **Cite** — every factual claim should point to a source file and page/slide or an official external source.

## Subject-specific emphasis

| Course | Required practical outputs |
|---|---|
| Microprocessor | 8086/8051 diagrams, interrupt/IVT calculations, PIC/PPI operation, pipeline explanation, IoT/FSM answers, source-verified past-paper practice |
| Operating Systems | scheduling Gantt charts, synchronization/deadlock reasoning, paging/address translation, page replacement, file allocation and security comparisons |
| Computer Architecture | datapath/control diagrams, multi-cycle state traces, pipeline timing/hazards, cache mapping, virtual-address translation, I/O/DMA comparisons |
| Electrical Drives | formula sheet with units/assumptions, motor sizing and duty calculations, transformer/DC/AC machine numericals, drive quadrants/braking, instrumentation error calculations |
| URED/MDP | chapter-wise definitions, structured long answers, Islamic political/social/economic concepts, rights/duties comparisons, exact course-text framing |
| Systems Analysis and Design | context and leveled DFDs, balancing, data dictionary, feasibility/cost-benefit, decision tables/trees, testing and implementation comparisons |
| Compiler Design | lexical analysis, parsing, syntax-directed translation, intermediate code, runtime environment and optimization only where supported by the verified syllabus and course notes |

## Quality rules

- Distinguish official syllabus, teacher notes, suggestions, solved papers, and third-party explanations.
- A suggestion is not an official syllabus.
- A past-paper filename is not evidence of its contents. Inspect the PDF before quoting it.
- Do not report question frequency unless the underlying papers were read and counted.
- Preserve page/slide numbers and exact marks.
- Mark uncertainty and conflicting versions.
- Do not claim a file has been reviewed just because it appears in the repository tree.
