<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Hansy Pierre, software developer in Montréal: backend, data and applied AI. A small mark of four squares, a bar and a dot sits beside the phrase: Deterministic first, AI second.">
</picture>

<br>
<br>

I build backend systems and data pipelines, and lately the engineering that sits around AI agents: the contracts, gates and audit trails that decide what a model is allowed to touch.

Four years at National Bank of Canada across data, Java backend, SRE and AI agents. Finishing a B.Eng. in Software Engineering at ÉTS (April 2027). Open to full-time roles.

Right now I'm building Boussole, an AI study tutor that is designed never to give away the answer.

<br>

## Selected work

Rules are cheap, testable and explainable, so they do the work they can do. A model handles what's left, behind a boundary it can't cross. Each project below draws that line in a different place.

<br>

### 01 &nbsp; [Boussole](https://github.com/hippync/boussole) &nbsp;<sub>CURRENT</sub>

<sub>TYPESCRIPT · HONO · POSTGRES + PGVECTOR · AMAZON BEDROCK &nbsp;—&nbsp; [architecture](https://github.com/hippync/boussole/blob/main/docs/ARCHITECTURE.md) · [20 decisions](https://github.com/hippync/boussole/blob/main/docs/DECISIONS.md) &nbsp;—&nbsp; design complete, build starting</sub>

A study tutor for engineering students that guides them to the answer instead of giving it. A general chatbot hands a stuck student the finished answer at 11 p.m. and skips the part where the learning happens. Boussole stays inside the professor's course, unlocks hints only after real attempts, and is designed never to hand over the solution to a course exercise.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/project-boussole-dark.svg">
  <img src="assets/project-boussole-light.svg" width="100%" alt="Diagram of a Boussole turn: an attempt passes an answer check and an effort gate in code. Only when code can't decide does it detour to a model, and every reply passes a validator before the student sees it.">
</picture>

**Deterministic.** Code decides everything that protects learning: whether an attempt is real, whether the answer is right, which hint level is allowed. Answer keys live in a Postgres schema the model's role can't read, and a bad reply becomes a golden case that blocks CI.

**AI.** The model writes content once, at authoring time: hints, feedback and visuals, all approved by the professor. At run time it only phrases a hint for this attempt or explains a mistake no known misconception matches.

<br>

### 02 &nbsp; [Jobs Radar QC](https://github.com/hippync/jobs-radar-qc)

<sub>PYTHON · NEXT.JS · SUPABASE · CLAUDE HAIKU · GITHUB ACTIONS &nbsp;—&nbsp; [live](https://jobs-radar-qc.vercel.app) · [architecture](https://github.com/hippync/jobs-radar-qc/blob/main/docs/architecture.md)</sub>

Every live tech job in Montréal and Québec, read straight from the companies' own applicant tracking systems rather than from job boards. I built it because I was checking a dozen career pages by hand every week to see what the market actually wanted.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/project-jobs-radar-qc-dark.svg">
  <img src="assets/project-jobs-radar-qc-light.svg" width="100%" alt="Diagram of Jobs Radar QC: a daily rule-based pipeline goes from ATS specs to fetch, extract, store and site with no model. A weekly model pass enriches jobs, gated by a canonical list before reaching the store.">
</picture>

**Deterministic.** A daily pipeline reads 51 companies across Greenhouse, Lever, Workable and Workday. Each ATS is three declarative spec files, and adding a company is one line of JSON. Location, seniority and stack come from rules and never call a model.

**AI.** Once a week, Claude Haiku reads full descriptions and fills in technologies the rules missed, from a fixed canonical list. Results are versioned by prompt hash, so changing the prompt re-enriches automatically.

<br>

### 03 &nbsp; [Fundamentals Kasten](https://github.com/hippync/fundamentals-kasten)

<sub>MARKDOWN · OBSIDIAN · PYTHON · CLAUDE CODE &nbsp;—&nbsp; [use the template](https://github.com/hippync/fundamentals-kasten/generate)</sub>

A Zettelkasten of 130 software engineering fundamentals: a Systems ladder and an AI ladder, 19 builds, 38 sources, a 28-week program. Every note ships empty on purpose, because recognition isn't knowledge. I fill it in as I learn.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/project-fundamentals-kasten-dark.svg">
  <img src="assets/project-fundamentals-kasten-light.svg" width="100%" alt="Diagram of Fundamentals Kasten: each note climbs from stub to drafted, explained and tested, and you write it. An AI examiner below is blocked from the notes by a hook: it asks, never writes.">
</picture>

**Deterministic.** Each concept opens with *Predict the failure*. Status moves from stub to drafted to explained to tested, and *tested* means you caused the failure yourself. A hook blocks any edit to the sections only you are allowed to write.

**AI.** Breakpoint, an optional Claude Code layer, acts as an examiner, not an author. It asks closed-book questions, critiques without rewriting, and schedules re-probes of what's fading.

<br>

<sub>ALSO, PAUSED &nbsp;—&nbsp; [Ops Sentinel](https://github.com/hippync/ops-sentinel): a deterministic safety gate between AI-proposed incident fixes and their execution. The validator is built; the rest is on hold.</sub>

<br>

## At work

<sub>NATIONAL BANK OF CANADA &nbsp;—&nbsp; 4 YEARS &nbsp;—&nbsp; DATA · JAVA BACKEND · SRE · AI AGENTS</sub>

- Helped build a **multi-agent SDLC workflow** with human-in-the-loop review, now available bank-wide.
- Rebuilt **~16,000 lines of undocumented SAS** in Snowflake, so every number can be explained.
- Automated infrastructure and observability with **Terraform, Datadog and GitHub Actions**.

<br>

## Toolbox

<table>
  <tr><td><sub>BACKEND</sub></td><td>Java, Spring Boot, Python</td></tr>
  <tr><td><sub>DATA</sub></td><td>SQL, Snowflake</td></tr>
  <tr><td><sub>INFRASTRUCTURE</sub></td><td>Terraform, GitHub Actions, Datadog</td></tr>
  <tr><td><sub>AI</sub></td><td>Agents, Claude API</td></tr>
  <tr><td><sub>WEB</sub></td><td>TypeScript, Next.js</td></tr>
</table>

<br>

---

<sub>MONTRÉAL &nbsp;—&nbsp; [LINKEDIN](https://linkedin.com/in/hansy-pierre) &nbsp;—&nbsp; OPEN TO FULL-TIME ROLES</sub>
