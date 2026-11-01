# ls-ai-tools

Open, non-commercial tools for an AI-native life sciences enterprise.

This repo collects the instruments behind the writing at [shahnawaz.ai](https://shahnawaz.ai): ways to read AI benchmarks without the marketing, map who is actually building what across life sciences, and work through what an AI-native version of each function looks like.

**Status:** early. The repo is scaffolded and tools ship incrementally. Watch or star the repo to follow progress.

---

## Principles

| Principle | What it means in practice |
|---|---|
| **Open by default** | Code, data schemas, and methodology live here under Apache-2.0. |
| **Evidence over opinion** | Every tool shows its sources and how it scores or categorizes things. |
| **Function-first** | Tools are organized by the business function they serve, not by technology. |

---

## Catalog

| Tool | Function | Description | Status |
|---|---|---|---|
| [[AI Benchmark Review]] | Cross-functional | Compare published model and agent benchmarks side by side, with notes on what each measures and where it fails to transfer to life sciences work. | 🟡 Building |
| [[Life Sciences AI Landscape]] | Cross-functional | Interactive map of the AI ecosystem across the life sciences value chain: categories, vendors, open-source projects, and gaps. | 🟡 Building |
| [[Tools for IT]] | IT | Patterns and calculators for the governed platform layer: AI gateways, FinOps for inference, DR for AI systems, data foundations. | ⚪ Planned |
| [[Tools for Clinical]] | Clinical | Trial design, operations, and data flow rethought with agents in the loop. | ⚪ Planned |
| [[Tools for Research]] | Research | Multi-omics and discovery workflows: data contracts, pipeline patterns, evaluation harnesses. | ⚪ Planned |
| [[Tools for Medical Affairs]] | Medical Affairs | Evidence synthesis and scientific communication with traceable sources. | ⚪ Planned |
| [[Tools for Regulatory]] | Regulatory | Submission readiness, document lineage, and AI governance aligned to emerging frameworks. | ⚪ Planned |
| [[Tools for Enterprise Architecture]] | Enterprise Architecture | Capability maps, reference architectures, and decision records. | ⚪ Planned |

**Status key:** 🟢 Available · 🟡 Building · 🔵 Curating · ⚪ Planned

---

## Repository layout

```
ls-ai-tools/
  README.md
  LICENSE                     Apache-2.0
  CONTRIBUTING.md
  tools/
    ai-benchmark-review/
    ls-ai-landscape/
    it/
    clinical/
    research/
    medical-affairs/
    regulatory/
    enterprise-architecture/
```

Each tool folder has its own `README.md` with purpose, status, scope, data sources and methodology, roadmap, and how to contribute.

---

## Contributing

- **Propose a tool:** [open an issue](https://github.com/nawazshahm/ls-ai-tools/issues/new) describing the problem, the target function, and the data sources.
- **Add to a dataset:** submit a pull request against the relevant YAML file (for the Landscape or Benchmark Review tools).
- **Attribution:** contributors are credited in the tool's README and the commit history.
- **What is not accepted:** proprietary, confidential, or employer-derived content of any kind.

See `CONTRIBUTING.md` for details.

---

## Related

- [Tools page on shahnawaz.ai](https://shahnawaz.ai/tools)
- [Thinking](https://shahnawaz.ai) — the essays this work supports

---

## Disclaimer

These tools are personal, non-commercial work. They are not derived from, and do not represent, the systems or intellectual property of my current or previous employers.

Licensed under [Apache-2.0](https://github.com/nawazshahm/ls-ai-tools/blob/main/LICENSE).
