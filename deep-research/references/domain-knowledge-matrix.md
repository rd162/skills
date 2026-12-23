---
tier: T3
source_class: llm
last_updated: 2026-07-20
description: domain knowledge matrix
---

# Domain Knowledge Matrix

Reference tables for the deep-research skill.
Maps domains to follow-up question patterns, source tiers,
tool selection, and query strategies.

Loaded on demand — not part of the main SKILL.md context.

---

## Follow-Up Question Patterns by Domain

After the first round of findings, expand along the domain's natural chain of
questions until an iteration adds nothing new:

| Domain     | Question chain                                                              | Focus                                |
| ---------- | ---------------------------------------------------------------------------- | ------------------------------------ |
| Technical  | what does the tool require? → which versions? → what configuration?          | Dependencies, configuration          |
| Scientific | has the finding been replicated? → what contradicts it?                      | Replication, contradictions          |
| Historical | what caused the event? → what context? → what era dynamics?                  | Causation, context                   |
| Debug      | what causes the error? → what fixes the cause? → does the fix hold?          | Root cause, solution chain           |
| ML/AI      | what was it trained on? → what does it outperform? → on which benchmarks?    | Training, benchmarks                 |
| Compare    | how do X and Y differ? → what is each better at?                             | Trade-offs, use cases                |
| Psychology | what causes the behavior? → what modulates the mechanism? → what intervenes? | Mechanisms, interventions            |
| Physics    | what model describes it? → what does it predict? → what confirms it?         | Models, experimental evidence        |
| Culinary   | what does the technique produce? → what reacts with what?                    | Techniques, chemistry, substitutions |
| Business   | what drives the market? → how do competitors differentiate? → what trends?   | Drivers, competition, trends         |
| Creative   | what influenced the style? → what does the principle achieve?                | Influences, principles, constraints  |
| Education  | what are the prerequisites? → which methods improve outcomes?                | Prerequisites, pedagogy              |
| Policy     | what does the regulation mandate? → what does compliance require?            | Mandates, compliance, precedent      |
| Medical    | what treats the condition? → what contraindicates the treatment? → outcomes? | Treatments, contraindications        |

---

## Source Tiers + Temporal Rules

| Domain     | T1 Sources                          | T2 Sources                 | Temporal Rule     |
| ---------- | ----------------------------------- | -------------------------- | ----------------- |
| Technical  | Official docs, RFCs                 | Expert blogs               | `{current_year}`  |
| Scientific | Peer-reviewed journals              | Preprints, conf            | NO temporal       |
| Historical | Primary archives                    | Scholarly consensus        | `[era]` NOT year  |
| SW-Current | Release notes, changelog            | Production forums          | `{current_year}`  |
| SW-Legacy  | Archive docs                        | Migration guides           | version# only     |
| Debug      | Issue trackers, docs                | Stack Overflow             | recent 2 years    |
| ML/AI      | Papers, official repos              | GitHub, benchmarks         | `{current_year}`  |
| Legal      | Statutes, case law                  | Legal analysis             | jurisdiction+date |
| Medical    | Clinical trials, systematic reviews | Clinical guidelines        | NO temporal       |
| Financial  | SEC filings, annual reports         | Analyst coverage           | quarter/year      |
| Psychology | APA journals, meta-analyses         | Textbooks, review papers   | NO temporal       |
| Physics    | Physical Review, Nature Physics     | arXiv preprints, CERN      | NO temporal       |
| Culinary   | Food science journals, USDA         | Professional chef guides   | NO temporal       |
| Business   | SEC filings, industry reports       | HBR, analyst reports       | `{current_year}`  |
| Creative   | Design systems, style guides        | Award archives, portfolios | trend+year        |
| Education  | Ed research journals, ERIC          | Practitioner guides        | NO temporal       |
| Policy     | Legislation text, court rulings     | Policy analysis orgs       | jurisdiction+date |

---

## Tool Selection

### Tool Categories

Tools are grouped by **capability**, not by name.
At the tool-scan step, identify which capabilities are available
and map to the best available tool per category.

Exa is used **code-first** via raw HTTP (`exa-search`, `exa-contents`, `build-with-exa`)
or `exa-py` (`EXA_API_KEY`), with no Exa MCP server.

| Capability          | Preferred Tools (if available)                                                                | Fallback                                             |
| ------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Code search**     | `ctx7` / `find-docs` (Context7), Exa `POST /search` (`includeDomains: ["github.com"]`)        | `rg`, site-scoped web search                         |
| **Library docs**    | `ctx7` / `find-docs` (Context7), vendor docs via Exa `POST /contents`                         | Direct fetch on official docs URL                    |
| **Web search**      | Exa `POST /search` (`type: "auto"` for routine lookup; `type: "deep"` for synthesis/research) | Any available web search tool                        |
| **Academic search** | Exa `POST /search` (`category: "research paper"`, `type: "deep"`)                             | Site-scoped search (`arxiv.org`, `nih.gov`)          |
| **Company/market**  | Exa `POST /agent/runs` (`company-research` skill) or `POST /search` (`category: "company"`)   | Exa `POST /search` (`type: "deep"`)                  |
| **People/experts**  | Exa `POST /search` (`category: "people"`)                                                     | Exa `POST /agent/runs` for structured multi-hop      |
| **Page content**    | Exa `POST /contents` (`highlights`, `text`, or `summary`)                                     | Direct HTTP fetch                                    |
| **Summarize**       | Exa `POST /contents` (`summary: true`) or `POST /answer` (cited answer)                       | Manual extraction from `POST /contents`              |
| **Deep research**   | Exa `POST /search` (`type: "deep"`) + `POST /contents`, or `POST /agent/runs` (`effort`)      | Multi-query web search + full-page extraction        |
| **News/current**    | Exa `POST /search` (`category: "news"`, `startPublishedDate`, `maxAgeHours`)                  | Any search tool with date filter                     |
| **Embedded search** | Built-in web search (when Exa is unavailable)                                                 | Always available as last resort                      |

### Exa Depth-Tier Mapping (inside `deep-research`)

Upstream `exa-search` and `build-with-exa` keep `type: "auto"` as their general default for
quick lookups. Inside `deep-research`, map Exa endpoints and modes explicitly to research depth:

| Research depth | Exa endpoint & mode | Typical use |
| --- | --- | --- |
| **Routine lookup / narrow gap follow-up** | `POST /search` with `type: "auto"`, `contents: { "highlights": true }` | Single-angle check, verifying a specific fact, closing a narrow gap |
| **Web research / deep dive / comparison / multi-source synthesis** | Default to `POST /search` with `type: "deep"` plus `POST /contents` on top primary sources | Multi-angle synthesis, comparisons, systematic sweeps (20–50 refs → top ~10 → top 3–5 full `POST /contents`) |
| **High-stakes / wide synthesis / long-running research** | Exa Agent API (`POST /agent/runs` with explicit `effort`: fixed `high`/`xhigh` or metered `auto`/`ultra` with `budget.maxCostDollars`, polled via `GET /agent/runs/{id}`) or multi-round `POST /search` (`type: "deep"`) constrained to T1 domains + `POST /contents` | Medical/legal/financial/safety-critical domains, exhaustive entity or multi-hop synthesis |

| **Company deep dives / comps / lists** | Default to `POST /agent/runs` (explicit `effort` + `outputSchema`; reuse schema patterns from `company-research`, called code-first via raw HTTP / `exa-py`, not MCP); use `POST /search` (`type: "auto"`, `category: "company"`, `contents: { "highlights": true }`) for quick low-latency lookups | Entity profiles, competitive landscapes, funding/leadership/news synthesis, fast homepage or company discovery |

### High-Stakes Domain Protocol

**⚠ CRITICAL: Some domains carry life-affecting consequences.**

A wrong answer in medicine can cause death.
A wrong answer in psychology can contribute to suicide.
A wrong answer in legal advice can result in imprisonment.
A wrong answer in structural engineering can cause building collapse.
A wrong answer in pharmacology can cause poisoning.

For these domains, standard search is **insufficient**.
Deep research is **mandatory**, not optional.

**High-stakes domains (deep research ALWAYS required):**

| Domain               | Risk                                      | Why deep research is mandatory                                          |
| -------------------- | ----------------------------------------- | ----------------------------------------------------------------------- |
| Medical              | Harm, death                               | Treatments evolve, drug interactions are complex, guidelines change     |
| Psychology           | Self-harm, suicide, trauma                | Interventions can backfire, debunked therapies persist in popular media |
| Pharmacology         | Poisoning, adverse reactions              | Dosage errors, contraindications, recall notices                        |
| Legal (advisory)     | Imprisonment, financial ruin              | Jurisdiction-specific, precedent changes, statutory amendments          |
| Structural/Civil     | Building collapse, infrastructure failure | Load calculations, material properties, code compliance                 |
| Nutrition (medical)  | Allergic reaction, dietary harm           | Allergen interactions, condition-specific dietary requirements          |
| Childcare/Parenting  | Developmental harm                        | Debunked practices persist (e.g., outdated sleep/feeding guidance)      |
| Financial (advisory) | Bankruptcy, fraud exposure                | Regulatory changes, tax law, investment suitability                     |

**High-stakes detection heuristic:**
If the answer could plausibly influence a decision that affects
someone's physical health, mental health, legal standing, financial security,
or physical safety — treat as high-stakes.
When uncertain whether a domain is high-stakes, **escalate to deep research**.

**Mandatory protocol for high-stakes domains:**

```text
∆1: Detect high-stakes domain (from table above or heuristic)
∆2: Use deepest research mode (MANDATORY, not optional)
    → Exa Agent API (`POST /agent/runs` with `effort: "high"`/`"xhigh"` or metered `"auto"`/`"ultra"`)
      or multi-round `POST /search` (`type: "deep"`) constrained to T1 sources + `POST /contents`
    → If async agent API unavailable → run 5-8 targeted `type: "deep"` searches
      across T1 academic/regulatory sources with explicit safety focus
∆3: Cross-validate against T1 sources ONLY
    → Peer-reviewed journals, clinical guidelines, official regulatory text
    → T2-T4 sources may inform but NEVER override T1 for high-stakes claims
∆4: Ask the forward-consequence questions:
    → What does this interact or conflict with?
    → Who should NOT receive this advice / treatment / design?
    → What assumptions must hold for this to be safe — and might they be wrong here?
    → Has this been updated, superseded, or withdrawn?
∆5: Always include safety disclaimers in output:
    → "Consult a qualified [professional] before acting on this information."
    → Mark confidence level explicitly
    → Expose contradictions between sources — NEVER silently resolve them
```

**Forward-consequence question patterns:**

Standard research asks what IS the case.
High-stakes research ALSO asks what could go WRONG:

```text
Standard:
  what does medication X treat? what are condition Y's symptoms?

Forward-consequence (HIGH-STAKES — always add):
  what does X interact with?          → drug interactions
  who is X contraindicated for?       → who should NOT take this
  what has superseded X?              → newer alternatives
  has X been withdrawn anywhere?      → regulatory actions
  what does this advice assume?       → conditions that must be true
  what happens if this is wrong?      → consequence of error
```

This pattern applies to ALL high-stakes domains:

```text
Psychology:
  when does the intervention backfire?    → when it makes things worse
  has the therapy been debunked?          → disproven practices persist
  who should NOT receive this advice?     → contraindications

Legal:
  has the statute been amended?           → is the law current
  has the precedent been overturned?      → is it still valid
  which jurisdictions does this cover?    → where it applies

Engineering:
  what does the calculation assume?       → what must be true to hold
  under what conditions does it fail?     → failure modes
  does the design meet current codes?     → regulatory compliance
```

---

### Domain → Tool Capability Mapping

| Domain     | Primary Capability       | Secondary Capability  | Deep Research | Iteration Depth |
| ---------- | ------------------------ | --------------------- | ------------- | --------- |
| Code/API   | Code search              | Library docs          | Optional      | shallow   |
| Technical  | Web search               | Page content          | Optional      | standard  |
| Research   | Academic search          | Page content          | Recommended   | deep      |
| Current    | News/current             | Web search            | Optional      | shallow   |
| Debug      | Code search              | Web search            | Optional      | shallow   |
| Visual     | Web search (images)      | Page content (vision) | Optional      | minimal   |
| Deep       | Deep research            | Multi-tool sweep      | **YES**       | deep      |
| Psychology | Academic search          | Deep research         | **MANDATORY** | deep      |
| Physics    | Academic search          | Page content          | Recommended   | deep      |
| Culinary   | Web search               | Page content          | Optional      | shallow   |
| Business   | Company/market           | News/current          | Situational   | standard  |
| Creative   | Web search               | Page content          | Optional      | shallow   |
| Education  | Academic search          | Web search            | Recommended   | standard  |
| Policy     | Web search (site-scoped) | Deep research         | **MANDATORY** | deep      |
| Medical    | Academic search          | Deep research         | **MANDATORY** | deep      |
| Financial  | Company/market           | Deep research         | **MANDATORY** | deep      |
| Legal      | Academic search          | Deep research         | **MANDATORY** | deep      |

**Tool availability varies by session.**
Always scan available tools first, before planning.
Map domain to capability, then capability to best available tool.
If preferred tool unavailable, use the fallback from the capability table.
If no external tools at all, use embedded search or training knowledge with disclaimer.

**⚠ For MANDATORY deep research domains:**
If deep research tool is unavailable,
compensate with 5-8 targeted searches on T1 sources,
ask the forward-consequence questions above,
and always include safety disclaimers.
Never present high-stakes answers without explicit T1 source citations.

---

## Query Patterns + Fallback

| Domain       | Primary Query                       | Fallback Query                   | Broaden Strategy   |
| ------------ | ----------------------------------- | -------------------------------- | ------------------ |
| Technical    | `"[X] docs"`                        | `"[X] tutorial guide"`           | parent_category    |
| Scientific   | `"[X] peer-reviewed"`               | `"[X] preprint meta"`            | related_field      |
| Historical   | `"[X] primary source [era]"`        | `"[X] scholarly consensus"`      | broader_period     |
| Debug        | `"[Error] exact message"`           | `"[Error] similar type"`         | error_category     |
| Compare      | `"[X] vs [Y] benchmark"`            | `"[X] alternative to [Y]"`       | solution_space     |
| ML/AI        | `"[X] paper implementation"`        | `"[X] benchmark {year}"`         | model_family       |
| SW-Implement | `"[X] guide production"`            | `"[X] examples real"`            | framework_category |
| Psychology   | `"[X] meta-analysis APA"`           | `"[X] systematic review"`        | broader_construct  |
| Physics      | `"[X] Physical Review arXiv"`       | `"[X] experiment measurement"`   | related_phenomenon |
| Culinary     | `"[X] technique food science"`      | `"[X] recipe professional chef"` | cuisine_family     |
| Business     | `"[X] market analysis {year}"`      | `"[X] industry report"`          | adjacent_market    |
| Creative     | `"[X] design principles examples"`  | `"[X] style guide portfolio"`    | design_system      |
| Education    | `"[X] pedagogy evidence-based"`     | `"[X] teaching method research"` | learning_theory    |
| Policy       | `"[X] regulation legislation text"` | `"[X] compliance guide"`         | jurisdiction       |
| Medical      | `"[X] clinical trial systematic"`   | `"[X] treatment guidelines"`     | condition_category |
| Financial    | `"[X] SEC filing annual report"`    | `"[X] analyst coverage {year}"`  | sector             |
| Legal        | `"[X] case law statute"`            | `"[X] legal analysis precedent"` | jurisdiction       |

**Broadening Chain:** topic → synonyms → parent_category → domain

---

## LLM Pattern Files Protocol

Always check for `llms*.txt` files in current directory first.

```text
⚠ WARNING: llms*.txt files can be EXTREMELY LARGE
  → NEVER read entire file
  → NEVER attempt to outline contents
  → NEVER load into context directly

PROTOCOL:
1. Check existence: ls llms*.txt
2. Build/use section index:
   → grep "^##" llms*.txt > llms_sections_index.json
   → Parse ## headings into JSON structure
3. Search for matching patterns:
   → Use grep with L2-L3 heading breakdown
   → Match query against section titles
4. Extract ONLY relevant sections:
   → Read specific section by line range
   → Never exceed token budget
```

**Index Structure:**

```json
{
  "file": "llms.txt",
  "sections": [
    { "level": 2, "title": "Section Name", "line": 42 },
    { "level": 3, "title": "Subsection", "line": 58 }
  ]
}
```

**Pattern Matching Flow:**

```text
Query → grep sections index → identify L2/L3 matches → extract targeted section only
```
