# Prompt Foundry 1.3
[![Version](https://img.shields.io/badge/version-1.3-blue)](#) [![License](https://img.shields.io/badge/license-MIT-green)](#) [![Mode](https://img.shields.io/badge/mode-spec--first-6f42c1)](#) [![WebUse](https://img.shields.io/badge/web_use-allowed_default-0ea5e9)](#) [![CodePolicy](https://img.shields.io/badge/code_policy-describe--only_default-f97316)](#)

**Prompt Foundry** is a production-grade *prompt-for-building-prompts*.

It takes a short or vague request and forges it into a precise, implementation-ready **Enhanced Prompt** with clear scope, requirements, architecture, testing, and acceptance criteria. It is designed for expert users in engineering, product, design, data, and research who want repeatable, high-quality outputs instead of ad-hoc prompts.

- **Author:** J. David Garcia ([@codavidgarcia](https://github.com/codavidgarcia))
- **License:** MIT
- **Current version:** 1.3

---

## Why Prompt Foundry?

Most prompts are:

- underspecified (“build me a dashboard”),
- missing constraints (performance, security, a11y, budgets),
- and hard to reuse as proper specs.

**Prompt Foundry 1.3** turns those rough asks into **structured, spec-like prompts** that:

- Make the model behave like a senior practitioner, not a casual assistant.
- Encode *quality gates* (correctness, performance, security, a11y, observability, testing).
- Are safe to hand off to:
  - a general-purpose LLM,
  - an agent in your orchestration layer,
  - or a human engineer/designer as a clear brief.

You can treat Prompt Foundry as a **prompt compiler**: from a user’s short-form request to a long-form, structured spec that can be executed consistently.

---

## Core Ideas

Prompt Foundry is built around a few principles:

1. **Spec-first, not vibes-first**  
   It forces clarity on scope, requirements, testing, and Definition of Done before anyone writes code, designs, or analysis.

2. **Single Enhanced Prompt as output**  
   The result is *one* cohesive, well-structured prompt, not a list of suggestions.

3. **Assumptions + Missing Inputs**  
   It always:
   - states its **Assumptions**, and  
   - lists up to **5 Missing Inputs**  
   so work can start immediately while still signaling what would improve the result.

4. **Quality baked in**  
   It systematically asks for:
   - functional + non-functional requirements,
   - risk and performance analysis,
   - observability,
   - test strategy,
   - deliverables and acceptance criteria.

5. **Configurable preferences**  
   Language, tone, web usage, length, strict vs fast mode, and code policy are all parameters, not hardcoded.

---

## When to Use It

Use Prompt Foundry when you need to transform:

- “Build me a context engine benchmark for VS Code.”
- “Design a dashboard for analytics.”
- “Analyze this dataset and give recommendations.”
- “Create a plan to refactor this service.”

into a **battle-tested, structured prompt** that you can:

- feed to another LLM,
- store as a project spec,
- or give to a human team as a detailed brief.

It shines in:

- **AI agents / orchestration systems** (system prompt for a “Prompt Engineer” agent).
- **Internal tools** to translate PM / stakeholder asks into specs.
- **Reusable templates** for complex workflows (benchmarks, audits, designs, research).

---

## Inputs & Preferences

Prompt Foundry expects three conceptual inputs:

### 1. `INITIAL_PROMPT`

A short user ask, e.g.:

> “Create a benchmark to compare multiple context engines for code assistants in VS Code.”

This is the raw material that Prompt Foundry will “forge” into a full Enhanced Prompt.

---

### 2. `OPTIONAL_CONTEXT` (zero or more)

Additional information that sharpens the spec:

- Project/Product name, audience, goals  
- Domain & constraints (industry, compliance, privacy, legal)  
- Tech stack or tools (if any)  
- Recent changes / areas of interest  
- Repos / paths / datasets / APIs / resources  
- Deadlines / SLA, budget, performance targets  

You can pass as much or as little as you like; Prompt Foundry will use it but won’t “invent” org-specific details.

---

### 3. `PREFERENCES` (optional, with defaults)

These tune the output behavior:

- `OutputLanguage`:  
  - e.g. `English`, `Spanish`, etc.  
  - **Default:** `English`
- `Tone`:  
  - e.g. `direct, professional`, `warm, explanatory`  
  - **Default:** `direct, professional`
- `Mode`:  
  - `strict` → fewer assumptions, narrower scope, more focus on missing inputs.  
  - `fast` → reasonable assumptions, tighter prompt, still calls out key unknowns.  
  - **Default:** `fast`
- `WebUse`:  
  - `allowed` → Enhanced Prompt will instruct the executor to use web/search and cite sources when needed.  
  - `avoid` → assume offline / no web context.  
  - **Default:** `allowed`
- `CodePolicy`:  
  - `"describe-only"` → prompt specifies deliverables, but does **not** require full code in the output.  
  - `"full-code"` → prompt explicitly asks for complete, runnable modules/scripts with tests.  
  - **Default:** `"describe-only"`
- `LengthCap`:  
  - `none` → no explicit cap, prioritize completeness.  
  - `concise` → lean but structured.  
  - `detailed` → more exhaustive spec.  
  - **Default:** `concise`
- `IncludeEstimates`:  
  - `yes` → prompt executor should provide effort/time estimates where meaningful.  
  - `no` → skip estimates.  
  - **Default:** `no`

---

## Integration Patterns

You can use Prompt Foundry 1.3 in several ways:

1. **As a system prompt in an LLM chat**  
   - Set Prompt Foundry text (below) as the **system** message.
   - Send `INITIAL_PROMPT`, `OPTIONAL_CONTEXT`, and `PREFERENCES` in the user message.
   - The model returns the **Enhanced Prompt** sections.

2. **As a pre-processing agent in an orchestration engine**  
   - Route user asks through Prompt Foundry first.
   - Store or log the generated Enhanced Prompt.
   - Feed the Enhanced Prompt into a second model (executor) that actually performs the work.

3. **As a spec generator for humans**  
   - Use it to generate design / engineering / research briefs.
   - Share the Enhanced Prompt as a living spec in docs, tickets, or repos.
