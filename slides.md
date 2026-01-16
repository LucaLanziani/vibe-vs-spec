---
# theme: default
theme: dracula
background: spec-vs-vibe.jpeg
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Vibe Coding vs SDD
  Presentation about the future of software engineering.
drawings:
  persist: false
transition: slide-left
css: unocss
---

# Vibe Coding
<span class="opacity-90">vs.</span>
# Spec-Driven Development

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    The Chaos & The Contract <carbon:arrow-right class="inline"/>
  </span>
</div>

---
layout: center
---

# Definitions



- **AI (Artificial Intelligence)**: Broad discipline of creating intelligent systems (includes Machine Learning). <br><span class="opacity-50 text-sm">e.g. Recommendation Engines, Computer Vision</span>
- **Model**: The mathematical engine (weights & architecture) trained on data. <br><span class="opacity-50 text-sm">e.g. Transformer, ResNet</span>
- **LLM**: A model trained on massive text data to predict and generate language. <br><span class="opacity-50 text-sm">e.g. GPT-4, Claude 3.5</span>
- **Agent**: An AI system enabled with tools and agency to achieve goals. <br><span class="opacity-50 text-sm">e.g. Devin, Cline</span>
- **Tools**: Capabilities (functions) an AI can execute to interact with the outside world. <br><span class="opacity-50 text-sm">e.g. Web Search, File System, API calls</span>
- **Agentic System**: A compound system where multiple agents or components work together. <br><span class="opacity-50 text-sm">e.g. CrewAI, LangGraph</span>
- **MCP (Model Context Protocol)**: An open standard connecting AI assistants to systems/data. <br><span class="opacity-50 text-sm">e.g. Claude Desktop + GitHub MCP Server</span>


---

# ✨ Vibe Coding

The "IT JUST WORKS" Era.


- **Definition**: A development style where natural language prompts drive code generation, prioritizing execution and "flow" over deep structural understanding.
- **Origin**: Popularized by Andrej Karpathy (early 2024) - *"I just write prompts and code happens. It's a vibe."*
- **The Shift**: Moving from writing syntax to curating behavior.
- **Tools**: Cursor, GitHub Copilot, Claude 3.5 Sonnet.
- **Platforms**: Lovable, v0.dev, Bolt.new.


<div class="mt-8 text-xl font-serif italic opacity-80">
  "If it compiles and passes the vibe check, ship it."
</div>

---

# 📐 Spec-Driven Development (SDD)

The "Design by Contract" Philosophy.


- **Definition**: Methodology that prioritizes the creation of precise, machine-readable specifications before implementation.
- **Origin**: Unclear, crystallized around 2024-2025 as a reaction to AI-generated code unpredictability. 
- **The Promise**: Determinism, stability, and team decoupling.
- **Tools**: spec-kit (GitHub), Kiro (Amazon), BMAD (Open Source), Tessel.


<div class="mt-8 text-xl font-serif italic opacity-80">
  "The spec is the single source of truth."
</div>

---
layout: two-cols-header
---

# The Philosophical Divide
<br/>
<br/>

::left::

## ✨ Vibe Coding

*The AI Native*

- **Motto:** "Does it feel right?"
- **Tools:** Cursor, Windsurf, V0.
- **Focus:** Speed & "Flow."

::right::


##  📐 Spec-Driven Development

*The Old Guard - The Professionals*

- **Motto:** "Measure twice, cut once."
- **Tools:** Cursor, Claude Code, Github Copilot.
- **Focus:** Determinism & Stability.


---
layout: center
---

# 📐 Spec-Driven Development (SDD)

The Contract is King. We define the shape of the universe before we populate it.
<br/><br/>

### Kiro

- requirements.md - High-level Product requirements with acceptance criteria.
- design.md - The system architecture and design decisions.
- tasks.md - The breakdown of work items for implementation.

<br/>

### BMAD

- PRD.md - Product Requirements Document.
- Architecture.md - System architecture and design.
- [Epic|Story]-xx.md - Definition of work items.

---
layout: center
---

# Who defines the Specs?

Different tools offer different levels of AI assistance in spec creation.

In general, the trend is towards AI-assisted spec generation.

You provide high-level requirements, and the AI helps draft the detailed specs.

Multiple iterations with human review ensure accuracy and completeness.

---
layout: default
---

# Kiro

A clone of Visual Studio Code tailored for Spec-Driven Development (and Vibe Coding).

<Youtube id="JOqLp1adGO4" width="70%" height="70%" />

Owned by Amazon, you need an account.

---
layout: center
---

# BMAD

A set of Agents, Workflows, Tasks and Templates to facilitate Spec-Driven Development.

```bash
your-project/
├── _bmad/
│   ├── bmm/                       # Method module
│   │   ├── agents/                # Agent files
│   │   ├── workflows/             # Workflow files
│   │   └── config.yaml            # Module config
│   └── core/                      # Core utilities
├── _bmad-output/                  # Generated artifacts (created later)
│   ├── PRD.md                     # Your requirements document
│   ├── architecture.md            # Technical decisions
│   ├── epics/                     # Epic and story files
│   ├── bmm-workflow-status.yaml   # Phase progress tracking
│   └── sprint-status.yaml         # Sprint tracking
└── .claude/                       # IDE configuration (if using Claude Code)
```
Where to start
```bash
npx bmad-method install
```

---
layout: center
---
# Why BMAD?

The complete ecosystem for Spec-Driven Development.

<v-clicks>

- **🤖 Agents**
  Specialized AI workers (Architect, Product Owner, Tech Lead) that understand the spec lifecycle.
- **🔄 Workflows**
  Orchestrated sequences (e.g., *Idea -> PRD -> Stories*) ensuring no step is skipped.
- **📝 Tasks**
  Discrete units of work assigned to agents, ensuring deterministic outputs.
- **📋 Templates**
  Standardized structures for PRDs, Architecture docs, and Epics to maintain consistency.

</v-clicks>

---
layout: center
class: text-center
---

# Demo

<div class="text-6xl pt-10">
  🚀
</div>

---
layout: center
class: text-center
---

# Questions?

<div class="text-6xl pt-10">
  🙋‍♂️
</div>
