<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Hansy Pierre, software developer in Montréal: backend, data and applied AI. A small mark of four squares, a bar and a dot sits beside the phrase: Deterministic first, AI second.">
</picture>

<br>
<br>

I build backend systems and data pipelines, and lately the engineering that sits around AI agents: the contracts, gates and audit trails that decide what a model is allowed to touch.

Four years at National Bank of Canada across data, Java backend, SRE and AI agents. Finishing a B.Eng. in Software Engineering at ÉTS (April 2027). Open to full-time roles.

<br>

## Selected work

Rules are cheap, testable and explainable, so they do the work they can do. A model handles what's left, behind a boundary it can't cross. The three projects below each draw that line in a different place.

<br>

### 01 &nbsp; [Jobs Radar QC](https://github.com/hippync/jobs-radar-qc)

<sub>PYTHON · NEXT.JS · SUPABASE · CLAUDE HAIKU · GITHUB ACTIONS &nbsp;—&nbsp; [live](https://jobs-radar-qc.vercel.app) · [architecture](https://github.com/hippync/jobs-radar-qc/blob/main/docs/architecture.md)</sub>

Every live tech job in Montréal and Québec, read straight from the companies' own applicant tracking systems rather than from job boards. I built it because I was checking a dozen career pages by hand every week to see what the market actually wanted.

| Deterministic | AI |
|:--|:--|
| A daily pipeline reads 51 companies across Greenhouse, Lever, Workable and Workday. Each ATS is three declarative spec files, and adding a company is one line of JSON. Location, seniority and stack come from rules and never call a model. | Once a week, Claude Haiku reads full descriptions and fills in technologies the rules missed, from a fixed canonical list. Results are versioned by prompt hash, so changing the prompt re-enriches automatically. |

<br>

### 02 &nbsp; [Ops Sentinel](https://github.com/hippync/ops-sentinel)

<sub>PYTHON · PYDANTIC · JAVA 21 · SPRING BOOT · TERRAFORM · AWS &nbsp;—&nbsp; [design decisions](https://github.com/hippync/ops-sentinel/tree/main/docs/adr) &nbsp;—&nbsp; in progress</sub>

A multi-agent incident-response pipeline whose real subject is the gate between *an AI proposed something* and *something executes*. Agents investigate an incident and propose a fix; nothing runs until a deterministic validator and a human have both said yes.

| Deterministic | AI |
|:--|:--|
| The validator is plain Python with no LLM: one tested rule per row of a risk register (blast radius, secrets, cost ceiling, rollback plan, injection). The executor's IAM scope is pinned in CI, so that even a fully manipulated agent couldn't reach outside its action set. | Triage and worker agents classify the alert, read logs, metrics and recent deploys, and propose a fix. They're designed, not built yet: the validator came first, on purpose. |

<br>

### 03 &nbsp; [Fundamentals Kasten](https://github.com/hippync/fundamentals-kasten)

<sub>MARKDOWN · OBSIDIAN · PYTHON · CLAUDE CODE &nbsp;—&nbsp; [use the template](https://github.com/hippync/fundamentals-kasten/generate)</sub>

A Zettelkasten of 130 software engineering fundamentals: a Systems ladder and an AI ladder, 19 builds, 38 sources, a 28-week program. Every note ships empty on purpose, because recognition isn't knowledge. I fill it in as I learn.

| Deterministic | AI |
|:--|:--|
| Each concept opens with *Predict the failure*. Status moves from stub to drafted to explained to tested, and *tested* means you caused the failure yourself. A hook blocks any edit to the sections only you are allowed to write. | Breakpoint, an optional Claude Code layer, acts as an examiner, not an author. It asks closed-book questions, critiques without rewriting, and schedules re-probes of what's fading. |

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
