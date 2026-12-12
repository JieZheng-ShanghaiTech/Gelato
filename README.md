# Gelato: A Broad-to-Local Agent for Jurisdiction-Aware Longitudinal Oncology Decision Support

<a href="./docs/paper.md"><img alt="AAAI-27 Main Technical Track" src="https://img.shields.io/badge/AAAI--27-Main%20Technical%20Track-1f4e9c?style=flat" height="25" /></a>
<a href="./docs/README.md"><img alt="Documentation" src="https://img.shields.io/badge/Docs-Documentation-0b7285?style=flat" height="25" /></a>
<a href="./CITATION.cff"><img alt="Release v0.1.0-research-preview.1" src="https://img.shields.io/badge/Release-v0.1.0--research--preview.1-6741d9?style=flat" height="25" /></a>
<a href="./LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-39785D?style=flat" height="25" /></a>

**English** | [简体中文](README.zh-CN.md)

**Siyu Tao, Yuanxian Li, Ruoyin Zhang, Peng Chen, Jie Zheng** · ShanghaiTech University  
Accepted to the Main Technical Track of **AAAI-27**, the 41st AAAI Conference on Artificial Intelligence (Montréal, February 2027). [Paper and retrospective evaluation](docs/paper.md)

> [!CAUTION]
> **Research software only.** Gelato is not a diagnostic or treatment system,
> does not place orders, and has not been validated for clinical deployment.
> Every terminal package is for clinician review only and must not be used for
> autonomous order entry.
>
> **仅供研究与临床人员审核，不用于诊断、治疗或自动下医嘱。**

We present **Gelato**, a broad-to-local TypeScript agent framework for evidence-governed, longitudinal oncology decision-support experiments. At each clinical decision point, Gelato updates a patient's longitudinal state from newly observed events, draws on multi-view evidence across jurisdictions to explore diverse candidate actions, and revises those candidates under patient-specific safety checks and target-region guidance before assembling an auditable package for clinician review.

**Key contributions**

- **Broad-to-Local Decision Support**: Separates cross-jurisdictional clinical option exploration from patient-specific safety review and regional-guideline adaptation, preserving plausible alternatives before local filtering.
- **Event-Driven Incremental Patient State**: Updates locked, evidence-bound longitudinal snapshots as new events arrive, conditioned only on information available at or before each decision point.
- **Multi-View Governed Evidence**: Combines source documents, topic hierarchies, knowledge graphs, and controlled literature retrieval under explicit model-facing, audit-only, and report-only visibility boundaries.
- **Fail-Closed, Traceable Output**: Enforces candidate-only intervention planning, deterministic safety checks, regional-guideline feasibility checks, and digest-verified final clinician-review packages.

## 📊 Overview

![Gelato framework overview: patient timeline to a clinician-review plan via (a) multi-view evidence base construction and retrieval, (b) event-driven incremental patient state tracking, (c) action exploration with multi-view evidence, and (d) safety- and jurisdiction-aware deliberation](./figs/overview.png)

**Figure 1. Gelato framework overview.** Given a patient's longitudinal timeline up to decision point *t*, Gelato separates broad exploration from local adaptation. **(a)** A multi-view evidence base — integrating drug labels, clinical guidelines, and literature via wiki-style documents, a knowledge graph, and controlled online search — returns a governed evidence report. **(b)** A state-modeling agent incrementally updates the longitudinal patient state representation 𝓡<sub>i,t</sub> from newly observed events. **(c)** A planning agent and specialized subagents explore candidate actions 𝓐<sub>i,t</sub> grounded in cross-jurisdictional evidence. **(d)** An independent reviewer agent evaluates each candidate for patient-specific safety and target-jurisdiction applicability; findings feed back into candidate revision before final verification and output.

| Panel | Role in Gelato | Repository packages |
| --- | --- | --- |
| **(a) Evidence base** | Governed multi-view retrieval and provenance | `@gelato/pi-knowledge-warehouse`, `@gelato/pi-evidence` |
| **(b) Patient state** | Evidence-bound, locked longitudinal snapshots | `@gelato/pi-evidence`, `@gelato/pi-semantic`, `@gelato/pi-patient-state` |
| **(c) Action exploration** | Candidate-only intervention planning | `@gelato/pi-intervention-planner` |
| **(d) Deliberation** | Safety review & regional-guideline proxy feeding revision | `@gelato/pi-clinical-safety-review` → `@gelato/pi-intervention-planner` |
| **Output** | Lineage/digest verification and clinician-review package | `@gelato/pi-final-verifier`, `@gelato/agent-core` |

Every stage fails closed when required evidence, bindings, policy versions, or trusted host capabilities are missing or inconsistent. See [Architecture](docs/architecture.md) and [Safety model](docs/safety.md).

## 🚀 Getting Started

Current release: `v0.1.0-research-preview.1` (source-first; none of its workspaces are published to npm).  
Requirements: **Node.js `>=22.19.0`** and **npm**.

### Run the Synthetic Demo

```bash
git clone https://github.com/davidwushi1145/Gelato.git
cd Gelato
npm ci
npm run build
npm run demo:synthetic
```

After dependencies are installed, the synthetic demo runs offline with networking denied over two fabricated cases and requires no API key, database, external model, or clinical dataset.

### Verify the Public Release

For the complete public release gate (build, workspace unit/contract/e2e tests, compatibility checks, synthetic demo, and release/pack audits):

```bash
npm run verify:public
```

## 🔬 Evaluation

### Reported Results (AAAI-27, Retrospective)

> [!NOTE]
> Retrospective offline evaluation on access-controlled oncology EHR cohorts reported in the AAAI-27 paper. ECQ and BCQ are 0–100 quality scores from three blinded LLM judges (higher is better); Gelato achieved 100.00% TVR across all three primary cohorts.

| Cohort (jurisdiction) | Gelato ECQ / BCQ | Strongest LLM baseline ECQ / BCQ | Summary |
| --- | ---: | ---: | --- |
| `MIMIC-IV-CANCER` (US) | **39.10 / 56.19** | 19.32 / 41.68 (`Protocolos-Clinicos-BR`) | Significant gain (Holm-adjusted paired bootstrap, p < 0.01) |
| `PIC-CANCER` (China, pediatric) | **21.55 / 46.02** | 20.67 / 44.39 (`Protocolos-Clinicos-BR`) | Highest numerical scores; nonsignificant |
| `BRATECA` (Brazil, 10 sites) | **48.19** / 64.44 | 47.29 / **68.76** (`DeepSeek-R1`) | Highest ECQ, second BCQ; nonsignificant (medication proxy) |
| `eICU-CANCER` (US, robustness) | **41.40 / 58.56** | 16.45 / 37.66 (`Protocolos-Clinicos-BR`) | ECQ 95% CI [38.55, 44.24] |

**Key findings**

- **Ablations & matched deliberation**: Removing incremental state tracking, the evidence base, or safety- and jurisdiction-aware deliberation degrades ECQ and BCQ across all three primary cohorts; in a matched same-run study (350 tasks / 200 cases), deliberation adds `+3.646` ECQ (95% CI `[3.088, 4.212]`).
- **Agentic & longitudinal baselines**: Across the three primary cohorts, Gelato outperforms `CliCARE` by a mean of `+13.81` ECQ / `+9.13` BCQ and also outperforms `Codex`.
- **Oncologist alignment**: On a blinded 10.02% stratified sample (223 recommendations), mean LLM-judge and aggregated oncologist scores correlate at Spearman ρ = 0.78 (95% CI `[0.70, 0.84]`).
- **Structural traceability**: All 200/200 audited final reports carried an evidence receipt, with 99.16% of final actions linked to at least one knowledge reference.

Full tables, metric definitions, paired broad-to-local vs. early-local analysis, and audit details are documented in [AAAI-27 paper and retrospective evaluation](docs/paper.md).

### What This Repository Verifies

`npm run demo:synthetic` exercises the public synthetic case pack with network access denied, verifying deterministic loading, field visibility boundaries, and the mandatory clinician-review notice. `npm run verify:public` runs the full workspace build, contract/unit/e2e test suites, compatibility checks, and public-release audits.

## 📦 Workspaces

| Package | Responsibility |
| --- | --- |
| `@gelato/schemas` | Shared closed schemas, canonicalization, and tool registries |
| `@gelato/pi-evidence` | Governed case and knowledge evidence |
| `@gelato/pi-semantic` | Thin adapter to an external semantic sidecar |
| `@gelato/pi-patient-state` | Evidence-bound patient-state snapshots |
| `@gelato/pi-knowledge-warehouse` | Knowledge-source governance and retrieval |
| `@gelato/pi-intervention-planner` | Candidate-only planning |
| `@gelato/pi-clinical-safety-review` | Safety review and regional feasibility proxy |
| `@gelato/pi-final-verifier` | Final verification and package construction |
| `@gelato/agent-core` | Host orchestration and durable PostgreSQL runtime |

The vendored `@earendil-works/pi-ai` and `@earendil-works/pi-agent-core` workspaces retain their upstream package names and MIT attribution; the latter adds the supported `./gelato` and `./gelato/testing` subpaths.

<details>
<summary>Compatibility with legacy ONCOLOOP identifiers</summary>

Gelato identifiers are canonical in this release: `@gelato/*`, `gelato_*`, and `GELATO_*`. Private `@oncoloop/*` re-export packages, legacy `oncoloop_*` canonical tool aliases, the `./oncoloop` Pi subpath, and legacy environment variables remain available for the `v0.1` preview with deprecation warnings. Persisted database names, historical error codes, and legacy digest domains remain readable indefinitely. See [ONCOLOOP to Gelato migration](docs/migration.md).

</details>

## 📚 Documentation

- [Documentation index](docs/README.md)
- [AAAI-27 paper and retrospective evaluation](docs/paper.md)
- [Getting started](docs/getting-started.md)
- [Architecture](docs/architecture.md)
- [Packages and public APIs](docs/packages.md)
- [Safety model](docs/safety.md)
- [Data governance and privacy](docs/data-governance.md)
- [Research methodology](docs/research-methodology.md)
- [ONCOLOOP to Gelato migration](docs/migration.md)
- [WeKnora integration](docs/integrations/weknora.md)
- [中文概览](README.zh-CN.md)

<a id="citation"></a>
## 📑 Citation

If you use Gelato or build on the AAAI-27 paper, please cite the paper and record the software version used. GitHub's *Cite this repository* button reads [CITATION.cff](CITATION.cff).

```bibtex
@inproceedings{tao2027gelato,
  author    = {Tao, Siyu and Li, Yuanxian and Zhang, Ruoyin and Chen, Peng and Zheng, Jie},
  title     = {{Gelato}: A Broad-to-Local Agent for Jurisdiction-Aware Longitudinal Oncology Decision Support},
  booktitle = {Proceedings of the Forty-First AAAI Conference on Artificial Intelligence},
  year      = {2027},
  note      = {Accepted to the AAAI-27 Main Technical Track, forthcoming}
}
```

## 🔒 Security, Support, and License

Report vulnerabilities through GitHub private vulnerability reporting; see [SECURITY.md](SECURITY.md). Use [GitHub Issues](https://github.com/davidwushi1145/Gelato/issues) for reproducible engineering bugs, not for clinical advice (see [SUPPORT.md](SUPPORT.md), [CONTRIBUTING.md](CONTRIBUTING.md), and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)). Gelato-owned code is [MIT licensed](LICENSE). Vendored and external components are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
