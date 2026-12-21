# Resume Evidence Tailor: a Claude Skill

A Claude skill that tailors a resume to a job posting using only facts the candidate has on file, keeps it on one page, and checks its own output before handing it over.

Give it a job description and a resume. It returns:
- **A tailored Word resume**
- **A report:** keyword match table, project scores, gap triage
- **A "Confirm Before Sending" list** of anything it couldn't verify

## The problem

Tailoring a resume for each job works: recruiters and applicant tracking systems look for the posting's own requirements. Doing it by hand takes a long time, though, and generic AI tailoring goes wrong in predictable ways:

1. **It invents things.** A metric that was never measured, a tool that was never used, a team project described as solo work. An invented fact on a resume is worse than a missing one, because it falls apart in the interview.
2. **It sounds AI-written.** "Leveraged", "spearheaded", "results-driven", and every bullet built the same way. Recruiters spot it by feel and stop reading.
3. **It breaks the layout.** Rewrites run longer, and a tidy one-page resume spills onto a second page, or the file is rebuilt and loses its formatting.
4. **It works only from the resume.** A one-page resume can't hold every project. When the best match for a job isn't on the page, a model either leaves it out or makes something up to fill the gap.
5. **It guesses silently.** Instead of saying "I don't know how many hours this saved", it picks a number.

## The solution at a glance

This skill turns each of those failure modes into a rule it has to pass, not a style preference:

- An **Evidence Bank** holds every true project, metric and self-study skill, so the skill can draw on more than what fits on one page without inventing anything.
- For each job it **ranks the top requirements**, then **scores every project** against them and swaps the best ones into the resume's project slots.
- It **edits a copy of the original .docx in place**, so styles, spacing and links survive.
- **Python checks** confirm that every number and tool has a source, that no line moved on the page, that links point at the right project, and that the wording avoids stock AI phrasing. The model fixes and re-runs until they pass.
- Anything it couldn't verify goes to **Confirm Before Sending** instead of into the file.

## Architecture

The skill is one folder with four kinds of parts. Each part loads only when a step needs it.

| Part | File | Role |
|---|---|---|
| Instructions | [`SKILL.md`](resume-evidence-tailor/SKILL.md) | The workflow: steps, rules, guardrails, output format |
| Knowledge base | [`evidence_bank.md`](resume-evidence-tailor/evidence_bank.md) | Every true fact, metric and project the candidate can use |
| Profiles | [`references/role_profiles.md`](resume-evidence-tailor/references/role_profiles.md), [`references/industry_profiles.md`](resume-evidence-tailor/references/industry_profiles.md) | What each role type screens for, and allowed industry vocabulary. Only the matching sections are read |
| Checks | [`scripts/check_resume.py`](resume-evidence-tailor/scripts/check_resume.py), [`scripts/ai_tells.py`](resume-evidence-tailor/scripts/ai_tells.py) | Deterministic checks the model runs and must pass before delivering |

```mermaid
flowchart TD
    JD[Job description or link] --> S0
    RES[Attached resume .docx] --> S00
    EB[evidence_bank.md<br/>Project Library + self-study skills] --> S00
    S00[Step 00: load evidence<br/>bracketed lines = unconfirmed, never used] --> S0
    S0[Step 0: rank top 5-8 JD requirements<br/>classify role type and industry] --> PR[Read only the matching sections of<br/>role_profiles.md and industry_profiles.md]
    PR --> T[Priorities 0-5: headline, skills, experience bullets,<br/>business impact, project scoring and swaps,<br/>summary, relevance pass]
    T --> D[Edit a copy of the .docx in place<br/>same sections, bullets, lines, spacing]
    D --> C{Checks}
    C --> C1[ai_tells.py<br/>stock AI words, trailing -ing clauses,<br/>filler pairs, em dashes]
    C --> C2[Unique opening verbs<br/>every bullet starts with a different word]
    C --> C3[check_resume.py<br/>facts vs sources, layout vs original, links]
    C1 & C2 & C3 -->|flag| D
    C1 & C2 & C3 -->|pass| OUT[Tailored .docx<br/>report.md: keyword table, project scores, gap triage<br/>Confirm Before Sending list]
```

More detail: [docs/architecture.md](docs/architecture.md).

## How it's implemented

### The workflow (`SKILL.md`)
`SKILL.md` runs top to bottom without stopping to ask questions:
1. **Step 00: load the evidence.** Read the resume and the Evidence Bank. Lines in `[brackets]` are unconfirmed and never used.
2. **Step 0: analyze the posting.** Rank the top 5–8 requirements and classify the role type and industry, which decides the profile sections to read.
3. **Priorities 0–5**, in order:
   - title alignment (the headline)
   - skills and keyword placement
   - experience bullets
   - business-impact wording
   - project scoring and swaps
   - the summary
   - a final relevance and removal pass
4. **Edit in place** under the one-page layout rules, run the checks, fix any flags, and write the report.

### The Evidence Bank
One structured entry per project. The fields drive both scoring and the honesty rules:

```markdown
### 1. Inventory Analytics with dbt
- **Status:** Completed
- **Origin:** Self-designed
- **Team / my part:** Solo. Built the whole project.
- **Best for roles:** Analytics Engineer, Data Engineer
- **Domain:** Retail / E-commerce
- **Tools and tech:** dbt, Snowflake, SQL, GitHub Actions
- **Results and metrics:** Daily stockout report for 40 stores
- **Link:** https://github.com/example/inventory-dbt
- **Ready-to-use bullets (one line each):**
  - Modeled 1.2M inventory snapshot rows into a 14-model dbt star schema on Snowflake
```

### Project scoring
Candidates are every project on the resume plus every filled-in Library project. Hard filters ("only when the JD asks for Kafka") drop some outright. The rest are scored against the top requirements:

| Signal | Points |
|---|---|
| Each top requirement the project clearly shows | +3 |
| "Best for roles" matches the role type | +2 |
| Domain matches the JD's industry | +1 |
| Has a real metric | +1 |
| Covers something the Experience section doesn't | +1 |
| Tutorial-based | −1 |

Projects are picked **one slot at a time, re-scoring after each pick**, so two projects that show the same thing don't take both slots. The winner **swaps** into the lowest-scoring project's slot with the same bullet count, and its GitHub link moves with it.

### The checks
- **`check_resume.py`** runs three checks, each printing PASS or CHECK:
  1. **Facts:** every number, together with the noun it counts, and every technical-looking term must appear in the original resume or the Evidence Bank. "40+ engineers" is flagged when the sources say "20+ engineers".
  2. **Layout:** both .docx files are rendered with the same converter (LibreOffice + `pdftotext`), and every line's page and vertical position is compared.
  3. **Links:** every hyperlink is matched to the Project Library entry that owns its URL.
- **`ai_tells.py`** counts stock AI words (target 0), "insights"/"stakeholders", "via", trailing "-ing" clauses, filler adjective pairs, em dashes, semicolons and any opening verb used 3+ times.
- **Unique opening verbs:** every bullet must start with a different word.

## Design decisions and trade-offs

- **A separate Evidence Bank instead of "just use the resume".** It turns "don't invent anything" into a rule the model can follow and a script can check. *Trade-off:* the candidate has to fill it in once and keep it current.
- **Honesty rules as data fields, not judgment.** "My part" limits what team work can be claimed. "Origin: Tutorial-based" blocks claims of original design. "Co-authors listed" blocks words like "solo". These are applied the same way every time.
- **Profiles loaded on demand.** Only the role and industry sections that match the job are read, which keeps the context small. Industry vocabulary is allowed only when the underlying fact is on file: "built anomaly alerting" is fine, "worked in banking" is not.
- **Scripts for the checks that matter most.** A model can drift on "is this number backed?" or "did this line move?", but code can't. Every flag left over must be explained in the report.
- **Layout parity instead of page count.** LibreOffice often lays out a Word file taller than Word does, so trusting its page count would mean cutting good content. Comparing line positions between the original and the tailored file, both rendered the same way, shows whether the footprint changed.
- **Edit in place, not rebuild.** Rebuilding loses the small spacing tricks that make a resume fit exactly one page.
- **"Confirm Before Sending" instead of mid-run questions.** The user gets a usable file right away and a short list to check. *Trade-off:* a fact the user could have supplied in five seconds is left out of this version.
- **Show soft requirements through facts.** "Cross-functional collaboration" becomes "report for finance analysts", not the pasted JD phrase.

Full reasoning: [docs/design-decisions.md](docs/design-decisions.md).

## Example

[examples/](examples/) walks through a fictional candidate applying for a Junior Analytics Engineer role:
- **Project swap:** a dbt project that shows **6 of the job's top 8 requirements** (score 22) replaces a forecasting project that shows none (score 3).
- **Keyword coverage** goes from **4/8 to 8/8** of the top requirements. This is a coverage estimate, not an ATS score.
- **Wording:** a repeated opening verb is fixed ("Built" → "Designed").
- **No guessing:** two unconfirmed facts (hours saved by a dashboard, the candidate's part on a team project) go to Confirm Before Sending instead of being guessed.

See [`sample_report.md`](examples/sample_report.md) and the [before](examples/resume_before.md) / [after](examples/resume_after.md) resumes.

<!--
## Results
Add real numbers here once you have them, for example:
- Used for N applications since <month year>
- Tailoring time: ~X min by hand → ~Y min with the skill
- Average keyword coverage: before A/8 → after B/8
-->

## Getting started

See [docs/quick-reference.md](docs/quick-reference.md). In short:
1. Fill in `evidence_bank.md`.
2. Zip the `resume-evidence-tailor` folder and upload it in Claude under **Customize → Skills**.
3. Attach your resume, paste a job description and run `/resume-evidence-tailor`.

## Repository layout

```
resume-evidence-tailor/        the skill (zip this folder to install)
├── SKILL.md                   workflow, rules, output format
├── evidence_bank.md           blank template: fill in your own facts
├── references/                role and industry profiles
└── scripts/                   check_resume.py, ai_tells.py
examples/                      a full run for a fictional candidate
├── sample_jd.md
├── sample_evidence_bank.md
├── resume_before.md
├── resume_after.md
└── sample_report.md
docs/
├── architecture.md            parts, flow, project scoring
├── quick-reference.md         install, set up, run, read the output
└── design-decisions.md        why it's built this way
```

## Adapting it

The role and industry profiles in `references/` are written for my own background and project names. To use the skill for someone else:
- Replace `evidence_bank.md` with their own facts.
- Update the "Put first" lines in `references/role_profiles.md`.
- Change the output file name pattern in `SKILL.md`.

My real Evidence Bank is not in this repository. The version here is a blank template.

## License

MIT. See [LICENSE](LICENSE).
