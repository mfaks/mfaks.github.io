# mfaks.github.io

Personal site for Muhammad Faks (`index.html`). Keep the single-page, monochrome, hairline-border editorial design intact.

## Content conventions

- **Source of truth:** Employers, titles, dates, and project tech stacks must stay aligned with `~/Desktop/career-hub/resume/variants/6)_Master/Muhammad_Faks_resume.tex`.
- **Projects section:**
  - Group projects into inline collapsible `<details class="panel">` panels by domain (`Applied AI`, `Systems`, etc.) so the page stays short as projects grow. Keep `Systems` strictly low-level.
  - Show each project's tech stack in `.project-stack` using the exact same tools and order listed on Master (`6)_Master/Muhammad_Faks_resume.tex`).
  - Keep each project description to a single concise, high-level summary sentence. Leave detailed metrics, methodology, and tables to the project READMEs and resumes.
- **Writing section:** Use the same `.panel` collapsible component as Projects.
- **Prose rules:** Run `humanizer` on edits. No em dashes, no semicolons, no trailing `, -ing` participial clauses, no stacked noun phrases, and no sloppy technical attribution.
