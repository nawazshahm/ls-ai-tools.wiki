# ls-ai-tools

**Open tools for an AI-native life sciences enterprise, and the toolkit I use to build them.**

This repo sits behind the writing at [shahnawaz.ai](https://shahnawaz.ai). The essays argue that building with AI in life sciences means unlearning how each function works and rethinking it from first principles. This is where that argument gets tested with working instruments.

It has two parts:

1. **What I build** — open tools, organized by the function they serve.
2. **My Toolkit: an AI SDLC** — the open-source stack and practices I use day to day, organized by lifecycle stage.

Everything is non-commercial and Apache-2.0. Nothing here is derived from current or previous employers.

**Status:** early. The repo is scaffolded; tools and toolkit notes land incrementally. Watch or star to follow.

---

## Principles

| Principle | In practice |
|---|---|
| **Open by default** | Code, data, schemas, and methodology live here. Curated tools are open source or have a free tier. |
| **Evidence over opinion** | Built tools show their sources and scoring. Curated tools come with a note on why they earned their place. |
| **Function-first** | Organized by the job to be done, not by vendor or technology. |
| **Spec before code** | Every tool starts with a written spec that agents build against and evals verify. |

---

## Part 1 — What I build

Two cross-functional instruments first, then one toolset per life sciences function.

| Tool | Function | What it does | Status |
|---|---|---|---|
| [[AI Benchmark Review]] | Cross-functional | Compares published model and agent benchmarks side by side, with notes on what each measures and where it fails to transfer to life sciences work. | 🟡 Building |
| [[Life Sciences AI Landscape]] | Cross-functional | Interactive map of the AI ecosystem across the life sciences value chain: categories, vendors, open-source projects, and gaps. | 🟡 Building |
| [[Tools for IT]] | IT | Patterns and calculators for the governed platform layer: AI gateways, FinOps for inference, DR for AI systems, data foundations. | ⚪ Planned |
| [[Tools for Clinical]] | Clinical | Trial design, operations, and data flow rethought with agents in the loop. | ⚪ Planned |
| [[Tools for Research]] | Research | Multi-omics and discovery workflows: data contracts, pipeline patterns, evaluation harnesses. | ⚪ Planned |
| [[Tools for Medical Affairs]] | Medical Affairs | Evidence synthesis and scientific communication with traceable sources. | ⚪ Planned |
| [[Tools for Regulatory]] | Regulatory | Submission readiness, document lineage, and AI governance aligned to emerging frameworks. | ⚪ Planned |
| [[Tools for Enterprise Architecture]] | Enterprise Architecture | Capability maps, reference architectures, and decision records. | ⚪ Planned |

**Status key:** 🟢 Available · 🟡 Building · 🔵 Curating · ⚪ Planned

Each tool folder under `tools/` has a README with purpose, scope, data sources and methodology, roadmap, and how to contribute.

---

## Part 2 — My Toolkit: an AI SDLC

How I actually build with AI, stage by stage. Each stage lists the tools, the practice that governs it, and what it produces. The tables are rendered from `stack/stack.yml`; setup notes, configs, and skills are on each stage page.

```
Think → Specify → Build → Evaluate → Ship → Operate → Learn
```

### 1. [[Think]] — frame the problem
| Tool | Role | Output |
|---|---|---|
| Claude | Thinking partner: first-principles decomposition, options, trade-offs | Problem statement, constraints |
| Obsidian | Working notes and prior art | Notes that later become essays |

**Practice:** write the problem down before touching code. If I can't explain why the current approach exists, I haven't started.

### 2. [[Specify]] — write it down before building
| Tool | Role | Output |
|---|---|---|
| Claude Skills | Reusable templates for specs, ADRs, and reviews | Consistent, repeatable documents |
| Markdown + Git | Specs live next to code and are versioned | `spec.md`, `adr/` |

**Practice:** spec-driven development. Agents build against a spec, not a conversation. The spec is the contract and the test oracle.

### 3. [[Build]] — agents do the typing
| Tool | Role | Output |
|---|---|---|
| Claude Code | Agentic coding from the terminal: multi-file changes, refactors, scaffolding | Working code with tests |
| GitHub Copilot | In-editor completion and boilerplate | Faster small changes |
| VS Code | Editor; settings and extensions on the stage page | — |
| MCP (Model Context Protocol) | Connects agents to GitHub, docs, and data | Agents with context, not guesses |

**Practice:** small, reviewable pull requests. Every agent change is diffed and read by a human before merge.

### 4. [[Evaluate]] — treat model behavior like code under test
| Tool | Role | Output |
|---|---|---|
| Evaluation harnesses (pytest + custom) | Automated checks on AI outputs against the spec | Pass/fail evals in CI |
| AI Benchmark Review (Part 1) | Which public benchmarks matter for the task | Model selection rationale |

**Practice:** no eval, no merge. Benchmarks inform model choice; evals verify behavior on my task.

### 5. [[Ship]] — reproducible, automated delivery
| Tool | Role | Output |
|---|---|---|
| GitHub Actions | CI/CD: validate, build, publish | Green pipeline, static builds, GitHub Pages |
| uv / pip | Reproducible Python environments | Locked dependencies |

**Practice:** if it isn't in the pipeline, it doesn't exist.

### 6. [[Operate]] — run it with visibility
| Tool | Role | Output |
|---|---|---|
| LiteLLM | Open-source gateway across model providers | One interface, usage and cost tracking |
| DuckDB | Lightweight analysis of logs and usage data | Cost and quality views without infrastructure |

**Practice:** FinOps from day one. Every call has an owner, a purpose, and a cost.

### 7. [[Learn]] — feed it back
| Tool | Role | Output |
|---|---|---|
| ADRs | Record what was decided and why | Searchable decision history |
| Life Sciences AI Landscape (Part 1) | Track what's changing in the ecosystem | Updated choices for the next cycle |
| shahnawaz.ai | Write up what worked and what didn't | Essays, patterns, updated skills |

**Practice:** every project ends with a note on what to unlearn next time.

---

## Repository layout

```
ls-ai-tools/
  README.md
  LICENSE                     Apache-2.0
  CONTRIBUTING.md
  tools/                      Part 1 — what I build
    ai-benchmark-review/
    ls-ai-landscape/
    it/
    clinical/
    research/
    medical-affairs/
    regulatory/
    enterprise-architecture/
  stack/                      Part 2 — my toolkit
    stack.yml                 tools by SDLC stage; single source for the tables above
    skills/                   reusable Claude skills (specs, ADRs, reviews)
    configs/                  VS Code settings, CI templates, dotfiles
    evals/                    evaluation harness templates
```

---

## Contributing

- **Propose a tool to build:** [open an issue](https://github.com/nawazshahm/ls-ai-tools/issues/new) with the problem, the function it serves, and the data sources.
- **Suggest a tool for the toolkit:** open an issue with the link, license, the SDLC stage, and the job it does better than what's listed.
- **Add to a dataset:** pull request against the relevant YAML file (`landscape.yml`, `benchmarks.yml`, `stack.yml`).
- **Attribution:** contributors are credited in the relevant README and the commit history.
- **Not accepted:** proprietary, confidential, or employer-derived content of any kind.

See `CONTRIBUTING.md` for details.

---

## Related

- [Tools on shahnawaz.ai](https://shahnawaz.ai/tools) — the public catalog
- [Thinking](https://shahnawaz.ai) — the essays this work supports

---

## Disclaimer

These tools and notes are personal, non-commercial work. They are not derived from, and do not represent, the systems or intellectual property of my current or previous employers. Third-party tools listed here belong to their respective owners; inclusion is a personal recommendation, not an endorsement by or of any organization.

Licensed under [Apache-2.0](https://github.com/nawazshahm/ls-ai-tools/blob/main/LICENSE).