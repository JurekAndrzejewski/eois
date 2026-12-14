# SDU MSc Thesis Writing Guidelines & Automated LLM Validation Rules

> **Sources:**
> 1. *Report Writing and Friends for Software BSc and MSc Projects* (Aslak Johansen, SDU, Jan 7, 2025) — primary normative reference ("The Bible").
> 2. *SDU MSc Example Theses* (`dsl4ifc`, `Distributed Tracing in Heterogeneous Systems`, `PEM`) — structural and methodological benchmarks (Design Science Research / Wieringa, Technology Transfer / Gorschek, Systematic Literature Review / Kitchenham & PRISMA, Performance Evaluation / Jain).

This document defines the complete set of rules, structural requirements, stylistic commandments, anti-patterns, and per-chapter criteria. It is structured so that local LLMs (e.g., Gemma, Mistral, Qwen) can audit generated LaTeX/Markdown drafts against every rule.

---

## 1. Core Principles & Mindset (Chapter 1 & 5.1–5.2)

- **RULE-CORE-01 (Report is the Primary Product):** The report is the sole graded artifact. Code exists to enable and validate the insights reported in the thesis. Never justify poor writing or missing documentation by pointing to the codebase.
- **RULE-CORE-02 (Grading via Weaknesses):** Under the Danish 7-point grading scale, grades are lowered by the number and severity of weaknesses across learning objectives. Eliminating *major weaknesses* (broken logical chain, unverified claims, vague definitions, missing evaluation) takes priority over polishing minor details.
- **RULE-CORE-03 (Verifiable Arguments & Precision):** Every claim, design choice, and conclusion must be backed by verifiable arguments, data, or citations. Vague definitions make solid arguments impossible.
- **RULE-CORE-04 (Storytelling via Units of Knowledge):** The report tells a coherent story of acquired *units of knowledge* moving from a well-defined problem toward a validated solution. Dead ends should not be forced into the main narrative merely to claim effort; include them only if they justify pruning a branch of the decision space.

---

## 2. Tools, LaTeX & Repository Conventions (Chapter 4.1–4.3 & Appendix A)

- **RULE-TOOL-01 (LaTeX & Version Control):** Write in LaTeX (based on Aslak Johansen's report template) stored in Git, with **one sentence per line** to keep diffs and merges clean.
- **RULE-TOOL-02 (Vector Graphics Only):** All diagrams, charts, and plots must be in standardized vector formats (`.pdf`, `.svg`, TikZ, PGFPlots, Graphviz). Never wrap rasterized screenshots inside a vector container.
- **RULE-TOOL-03 (Code Inclusion):** Never include screenshots of code. Use proper LaTeX code listings (`listings` / `minted`) formatted for the report, showing only non-trivial snippets.
- **RULE-TOOL-04 (Pre/Post Conditions in Comments):** Every section and subsection must include LaTeX comments specifying `% pre:` (what has already been established before this section) and `% post:` (what concrete conclusion/artifact this section delivers) to enforce the logical chain.
- **RULE-TOOL-05 (Continuous Glossary & Abbreviations):** Maintain an up-to-date glossary/list of abbreviations from day one. Every domain-specific acronym must be defined upon first use.
- **RULE-TOOL-06 (LaTeX Formatting Conventions):**
  - Use `\cite{...}` preceded by a non-breaking space `~` (e.g., `... flat~\cite{paper1}.`).
  - Use consistent custom macros (e.g., `\textdesc{...}` / `\descitem{...}`) for project-specific terminology definitions.
  - Keep standard line spacing (never inflate line spacing to artificially lengthen the report).

---

## 3. End-to-End Report Structure & Logical Chain (Chapter 4.4)

The report structure forms a **proof chain** linking the discovered problem to the conclusion. Breaking any link in this chain is a **major weakness**:

$$\text{Problem} \rightarrow \text{Process} \rightarrow \text{Approach} \rightarrow \text{Requirements} \rightarrow \text{Related Work} \rightarrow \text{Analysis} \rightarrow \text{Design} \rightarrow \text{Implementation} \rightarrow \text{Evaluation} \rightarrow \text{Discussion} \rightarrow \text{Future Work} \rightarrow \text{Hindsight} \rightarrow \text{Conclusion}$$

### Canonical Chapter Mapping (Aligned with SDU Example Theses)
1. **Abstract** *(written last)*
2. **Chapter 1: Introduction** (Context / Industrial Collaboration, Problem Statement & Research Questions $Q_1\text{–}Q_n$, Approach, Terminology, Reading Guide)
3. **Chapter 2: Process** (Planned vs. Actual Timeline, Agile / Iterative Workflow, Research Methodology: Design Science Research [Wieringa] & Technology Transfer [Gorschek])
4. **Chapter 3: Related Work** (Existing / Baseline System in Company + Systematic Literature Review [Kitchenham / PRISMA 2020] structured by Research Questions / Themes)
5. **Chapter 4: Requirements** (Elicitation Process, Functional Requirements $FR$, Non-Functional Requirements $NFR$ / Quality Attributes, Prioritization e.g. MoSCoW, Scoping / Exclusions)
6. **Chapter 5: Analysis** (Domain Formalization, Requirement Elaboration, Decision Space Exploration & Pruning, Architectural/Mathematical Foundations)
7. **Chapter 6: Design** (Design Goals & Constraints, High-Level System Architecture, Component & Data Flow Diagrams, Protocol / DSL Grammar / Schema Design)
8. **Chapter 7: Implementation** (Programming Paradigm & Language Justification, *Only* Non-Trivial Implementation Details — no `for` vs `while` loops)
9. **Chapter 8: Evaluation** (Experimental Methodology [Wieringa Empirical Cycle & Jain], Factors/Levels, Workload, Automation & Reproducibility, Results per Iteration/Criterion)
10. **Chapter 9: Discussion** (Evaluation against $FR$ and $NFR$, Interpretation & Hypotheticals/Scaling, Threats to Validity [Internal, Construct, External, Reliability], Hindsight / Process Reflection)
11. **Chapter 10: Future Work** (Concrete shortcomings mapped to actionable next research steps)
12. **Chapter 11: Conclusion** (Loop closure: Recap of work $\rightarrow$ Highlights of results vs. original problem $\rightarrow$ Solved vs. unsolved parts)
13. **Bibliography** & **Appendices** (Source Code Repository, Initial Project Plan, Full SLR Protocols & Criteria, Raw Benchmark Data)

---

## 4. The Eleven Commandments of Writing (Chapter 5.3)

Every paragraph and section must satisfy all 11 commandments:

| ID | Commandment | Concrete Validation Criterion |
| :--- | :--- | :--- |
| **CMD-01** | **Make the Effort** | Text shows deliberate structure, zero filler, precise punctuation, and careful editing. |
| **CMD-02** | **It Has to Make Sense** | Every section, paragraph, and decision has an explicit, logical reason for existing in that exact spot. |
| **CMD-03** | **Give and Take Credit** | Clear boundary between prior art (cited) and the author's own insights/artifacts (explicitly claimed). Unclear credit erodes trust. |
| **CMD-04** | **Best Practices are Fallacies** | Never justify a choice solely by saying "it is a best practice." Critically evaluate fit to context and explain any deliberate deviations. |
| **CMD-05** | **Do Not Underestimate Experimental Evaluation** | Evaluation design accounts for tooling, repetitions, warm-up/cooldown, post-processing, and iterative redesigns (time estimate $\times \pi$ or $\times 4$). |
| **CMD-06** | **Respect Your Audience** | Assume an IT MSc-level reader printing on **A4 paper**. All figure labels, axes, and legends must be legible without digital zooming. |
| **CMD-07** | **One Sentence, One Message** | Each sentence delivers a single, clear point. Split multi-clause sentences carrying multiple distinct claims. |
| **CMD-08** | **A Text Should Be Self-Contained** | (a) Prose must state the takeaway of every figure/table so the reader is not forced to jump away to understand the text. (b) Every figure/table must be understandable from its caption and legend alone without hunting through prose. |
| **CMD-09** | **The Specific-Generic Spectrum** | Statements must be as general as possible without becoming false for any edge case, and never overly narrow when describing a general mechanism. |
| **CMD-10** | **Make the Argument Explicit** | Never skip intermediate reasoning steps or rely on implicit assumptions. Spell out the full causal chain. |
| **CMD-11** | **Remember the Context** | Explicitly establish domain context for overloaded terms (e.g., *latency*, *coupling*, *technical*, *throughput*). |

---

## 5. Coverage & Constructive Pieces (Chapter 5.4–5.6)

- **RULE-COV-01 (Decision Space Coverage & Pruning):** Whenever making a technical or methodological choice, map the full decision space (enumerate all viable options), explicitly prune dead ends with concrete rationale, and analyze interactions between coupled decisions. Use a decision DAG/table as an index for complex multi-aspect choices.
- **RULE-PIECE-01 (Three-Part Contributions):** Ensure contributions cover: (i) *Problem identification*, (ii) *Problem analysis*, and (iii) *Solution proposition* including explicit *tradeoffs*.
- **RULE-PIECE-02 (Domain vs. Project Terminology):**
  - *Domain-Specific Terminology:* Strictly adhere to established academic/industry terms (never invent custom synonyms for standard concepts).
  - *Project-Specific Terminology:* Explicitly define any new project concept before using it, highlighted with consistent formatting.
- **RULE-PIECE-03 (Floats Referencing):** Always refer to figures/tables by number (`Figure~\ref{...}`, `Table~\ref{...}`). Never write "the figure below/above."
- **RULE-PIECE-04 (Inline Enumerations):** When listing premises or consequences inside a paragraph, preserve prose flow using inline lowercase Roman numerals: `(i) ..., (ii) ..., and (iii) ...` rather than breaking paragraphs with excessive bullet lists.
- **RULE-PIECE-05 (Citations as Documentation):** Place citations at the end of the factual statement (`... flat~\cite{paper1}.`) rather than as the grammatical subject (`According to \cite{paper1}...`). Prefer peer-reviewed open sources over paywalled papers, internal docs, or personal correspondence (if citing correspondence, name the counterparty).
- **RULE-PIECE-06 (Narrative-Driving Questions):** Explicitly pose and answer analytical questions where appropriate, specifically:
  - *"From a scientific point of view, why does it matter?"* (justifies entering a research area).
  - *"What is the underlying fundamental mechanism?"* (extracts the "active ingredient" to identify equivalent alternatives).

---

## 6. Forbidden Anti-Patterns & Paragraph Self-Check (Chapter 5.7)

### Mandatory 4-Question Check After Every Paragraph
1. *What does the reader know at this exact point?*
2. *Are there any unsupported logical implications?*
3. *Are there any unnecessarily convoluted sentence constructs?*
4. *Is there any potential for misunderstanding?*

### The 9 Forbidden Anti-Patterns (Linter Rules)

- **ANTI-01 (`Use-Before-Definition`):** Never use a term, acronym, symbol, or component name before it has been formally introduced and defined.
- **ANTI-02 (`Overuse of Utilize`):** Replace `"utilize"` with `"use"` everywhere, unless specifically referring to resource *utilization* (e.g., CPU/memory utilization).
- **ANTI-03 (`Reason-Therefore-Reason`):** Never connect two independent reasons with `"therefore"` (which creates a false conflict). Use `"Due to the combination of R1 and R2, ..."` or `"As R1, R2 and therefore ..."` for causal chains.
- **ANTI-04 (`Sentence Repetition`):** Never state the same idea twice in consecutive sentences. Instead, state the general principle once, followed by a concrete example.
- **ANTI-05 (`Two Paragraphs for Single Purpose`):** Every paragraph must have exactly **one** unique purpose (*"There can be only one!"*). Two consecutive paragraphs must never serve the same purpose.
- **ANTI-06 (`Should Without a Question`):** Never start a declarative sentence with the word `"Should"` (which signals an interrogative). Flip it (e.g., `"Research should..."`).
- **ANTI-07 (`Triple Linespacing`):** Maintain normal, compact typography; never artificially expand line spacing.
- **ANTI-08 (`First Person Pronouns Misuse`):**
  - Default to passive/impersonal construction when the **action** matters rather than the actor (e.g., *"After 3 seconds, the load was stopped"* instead of *"I stopped the load"*).
  - Never substitute `"we"` with vague third-person phrases like *"the group"* or *"the author"* (which triggers *"Which group?"*).
  - Use `"we"` (or explicit ownership) **only** when assigning responsibility for a deliberate design/scoping decision (e.g., *"We decided not to implement..."*).
- **ANTI-09 (`Since-Since Constellation`):** Never write nested `"S1, since S2a, since S2b"` (ambiguous scoping). Split into separate sentences or use `"Because S2a then S2b, and thus S1"`.

---

## 7. Chapter-Specific Requirements (Chapters 6–18 & Example Theses)

### Chapter 6 (Report Title)
- **RULE-CH06-01:** Title must be stable (changing it later requires formal administrative approval), incorporate key domain keywords (for diploma/employer signaling), and may optionally combine an acronym, wordplay, or familiar phrase.

### Chapter 7 (Introduction)
- **RULE-CH07-01:** Include: (i) **Context** (concise introduction of domain and industrial partner, ~1 paragraph–1 page), (ii) **Problem Statement** (research question decomposed into clear sub-questions $Q_1\text{–}Q_n$, strictly without solution details), (iii) **Approach** (high-level technical and methodological strategy, ~0.5 page), (iv) **Terminology** (foundational domain & project definitions), and (v) **Reading Guide** (1 paragraph mapping each chapter to the problem-solving flow).

### Chapter 8 (Process)
- **RULE-CH08-01:** Present the **Planned vs. Actual Timeline** (Gantt chart) and explain deviations transparently.
- **RULE-CH08-02:** Explicitly justify the research and engineering methodology (e.g., **Design Science Research** [Wieringa] combining the Design Cycle and Empirical Cycle, **Technology Transfer Model** [Gorschek] for academic vs. static industrial validation, and iterative/agile sprints with weekly supervisor agendas).

### Chapter 9 (Related Work & SLR)
- **RULE-CH09-01:** Ground the work in prior art ("standing on the shoulders of giants") and analyze existing baseline systems at the industrial partner to demonstrate why current tools fail to meet the requirements.
- **RULE-CH09-02 (SLR Reproducibility & Documentation):** Document the full SLR pipeline so it is reproducible: search strings, databases, inclusion/exclusion criteria ($I \cap \overline{E}$), staged filtering stages with exact counts (PRISMA 2020 flow diagram), snowballing stopping conditions, and any automated screening validation (reporting inter-rater / LLM agreement $\kappa$ and human validation sample).
- **RULE-CH09-03 (Synthesis Structure):** Structure the literature synthesis by **Research Questions ($Q_1\text{–}Q_n$)** or cross-cutting **Themes** (not a flat paper-by-paper summary when $N$ is large), extracting findings, metrics, methodologies, and research gaps.

### Chapters 10–12 (Requirements, Analysis, Design)
- **RULE-CH10-01 (Requirements):** Distinguish **Functional Requirements ($FR$)** from **Non-Functional Requirements ($NFR$ / Quality Attributes)** with measurable thresholds, prioritize them (e.g., MoSCoW), trace them to stakeholders/SLR findings, and explicitly document scoped-out features.
- **RULE-CH11-01 (Analysis):** Formalize the problem domain, elaborate on requirements, explore and prune the solution/decision space, and establish contextual assumptions for synthetic validation (Wieringa's *similarity argument*).
- **RULE-CH12-01 (Design):** Present the architecture top-down (principal components and their interactions first, then underlying mechanisms). Omit implementation-level overfitting from design diagrams.

### Chapter 13 (Implementation)
- **RULE-CH13-01:** Justify programming language and paradigm fit (e.g., leveraging Python's `asyncio` event loop and data structures rather than forcing heavy Java-style OOP). Document **only** extraordinary/non-trivial mechanisms (e.g., DSL parser/AST compilation, event-matching dispatch algorithms).

### Chapter 14 (Evaluation)
- **RULE-CH14-01 (Experimental Rigor — Wieringa & Jain):** Explicitly state: (i) validation criteria/metrics ($NFR$s), (ii) selected technique (real measurement vs. simulation/analytical), (iii) factors and levels, (iv) workload specification, (v) experimental design/sequence and repetitions, and (vi) automated data collection & post-processing pipeline.
- **RULE-CH14-02 (Correctness & Presentation):** Separate correctness verification from performance evaluation. Automate data export from raw CSV/JSON directly into LaTeX tables/PGFPlots to eliminate manual copy-paste errors.

### Chapters 15–18 (Discussion, Future Work, Conclusion, Abstract)
- **RULE-CH15-01 (Discussion):** Interpret evaluation results against $FR$ and $NFR$, reason about scaling/hypotheticals beyond lab limits, explicitly address **Threats to Validity** (*Internal, Construct, External, Reliability*), and include **Hindsight / Process Reflection** (what went wrong and what would be done differently).
- **RULE-CH16-01 (Future Work):** Structure by concrete project shortcomings—first describe the limitation, then propose the actionable research/engineering extension.
- **RULE-CH17-01 (Conclusion):** Close the loop with Chapter 1 in three parts: (i) brief recap of what was done, (ii) summary of key results/arguments relative to the problem statement, and (iii) explicit statement of what is solved vs. what remains unsolved.
- **RULE-CH18-01 (Abstract — Written Last):** Standalone summary containing: (i) Scene/Context (1–5 sentences), (ii) Problem definition (1–3 sentences), (iii) Approach (1–4 sentences), and (iv) Results & main takeaways including what went well/poorly (2–4 sentences).

---

## 8. Machine-Readable Audit Prompt for Local LLMs

Use the prompt below with local models (e.g., `gemma`, `mistral`, `qwen`) to verify any drafted LaTeX/Markdown section against this specification:

```text
You are a strict academic thesis auditor enforcing SDU MSc Report Writing Guidelines (Aslak Johansen's "Report Writing and Friends").
Audit the provided text against ALL rules below and output ONLY a structured JSON report of violations. If there are no violations, return {"status": "PASS", "violations": []}.

CHECKLIST TO ENFORCE:
1. ANTI-01 (Use-Before-Definition): Is any acronym, technical term, or project concept used before being defined?
2. ANTI-02 (Overuse of Utilize): Does the word "utilize" (or "utilized"/"utilizing") appear where "use" would suffice (outside "resource utilization")?
3. ANTI-03 (Reason-Therefore-Reason): Are two reasons joined with "therefore"?
4. ANTI-04 (Sentence Repetition): Do consecutive sentences repeat the same idea instead of moving from general claim to concrete example?
5. ANTI-05 (Two Paragraphs for Single Purpose): Do two adjacent paragraphs serve the exact same narrative purpose?
6. ANTI-06 (Should Without a Question): Does any declarative sentence start with "Should"?
7. ANTI-08 (First Person Pronouns): Are "I", "we", "our", or vague substitutes ("the group", "the author") used when reporting neutral actions instead of deliberate design decisions?
8. ANTI-09 (Since-Since Constellation): Does any sentence use nested "since ..., since ..."?
9. CMD-04 (Best Practices Fallacy): Is any choice justified merely as "best practice" without context-specific argumentation?
10. CMD-07 (One Sentence, One Message): Are any sentences overloaded with multiple unrelated claims?
11. CMD-08 (Self-Contained Text & Floats): Are figures/tables referenced without stating their takeaway in the prose, or referenced via "below/above" instead of by number?
12. CMD-10 (Explicit Argument): Are there unsupported leaps in logic or missing causal steps?
13. RULE-PIECE-04 (Inline Enumerations): Are short in-paragraph lists formatted with (i), (ii), and (iii) rather than choppy bullet points?
14. RULE-PIECE-05 (Citations): Are citations used as grammatical subjects ("According to \cite{...}") instead of end-of-clause documentation ("...~\cite{...}")?
15. RULE-TOOL-04 (Pre/Post Conditions): Are % pre: and % post: comments present and aligned with the section content?

OUTPUT FORMAT (JSON):
{
  "status": "PASS" | "FAIL",
  "violations": [
    {
      "rule_id": "e.g., ANTI-02",
      "quote": "exact offending sentence or phrase",
      "explanation": "why this violates the rule",
      "suggested_fix": "rewritten compliant version preserving original meaning"
    }
  ]
}
```