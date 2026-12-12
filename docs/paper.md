# AAAI-27 Paper and Retrospective Evaluation

**Title:** Gelato: A Broad-to-Local Agent for Jurisdiction-Aware Longitudinal Oncology Decision Support  
**Authors:** Siyu Tao, Yuanxian Li, Ruoyin Zhang, Peng Chen, Jie Zheng (ShanghaiTech University)  
**Venue:** Accepted to the Main Technical Track of the 41st AAAI Conference on Artificial Intelligence (AAAI-27), Montréal, February 2027

> **Research software only.** Retrospective offline benchmark results from the
> AAAI-27 paper and its supplementary material; see [Safety model](safety.md).

## Method overview

![Gelato framework overview](../figs/overview.png)

The paper formulates longitudinal oncology decision support as a temporally
grounded, jurisdiction-aware next-action recommendation problem over medication
and diagnostic-test actions. At each decision point $t$, Gelato operates over
patient events available at or before $t$ and separates broad clinical
exploration from local adaptation, using the shared multi-view evidence layer
(Figure panel a) to support both state tracking (b) and action exploration (c):

1. **Event-driven incremental patient-state tracking:** detects clinically
   meaningful state changes from newly observed events and incrementally updates
   a locked, provenance-bound longitudinal patient state representation.
2. **Action exploration with multi-view evidence:** retrieves complementary
   cross-jurisdictional evidence from a governed knowledge layer (source
   documents, topic hierarchy, knowledge graph, and controlled live literature)
   to generate diverse, jurisdiction-agnostic candidate actions.
3. **Safety- and jurisdiction-aware deliberation:** evaluates candidates
   independently for patient-specific safety constraints and target-jurisdiction
   applicability, revises and re-ranks the candidate set using that feedback,
   and verifies lineage before emitting a traceable clinician-review package.

See [Architecture](architecture.md) for how these conceptual stages map onto the
four runtime stages and TypeScript packages in this repository.

## Reported retrospective evaluation

The primary evaluation spans three real-world retrospective oncology EHR cohorts
across the United States, China, and Brazil, comparing Gelato (using GPT-5.4 as
its backbone LLM at temperature 0) against seven general-purpose, open-weight,
and domain-specific LLM baselines (`GPT-5.4`, `Protocolos-Clinicos-BR`,
`GLM-5.2`, `Qwen3.6-27B`, `DeepSeek-V4-Flash`, `DeepSeek-V4-Pro`, and
`DeepSeek-R1`). An additional U.S. cohort (`eICU-CANCER`) evaluates
within-jurisdiction robustness against the two strongest baselines (Supplement
§S11). Source cohort counts describe the underlying cohorts rather than the
number of scored decision opportunities.

| Cohort and role | Gelato TVR | VAC | CBQ | ECQ | BCQ | Summary from paper |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `MIMIC-IV-CANCER` (US, 1 site; 12,115 patients, 27,194 visits, 5 cancer types) | 100.00% | 100.00% | 39.10 | 39.10 | 56.19 | Exceeded the strongest LLM baseline (`Protocolos-Clinicos-BR`: ECQ 19.32, BCQ 41.68) under Holm-adjusted patient-clustered paired bootstrap ($p < 0.01$). |
| `PIC-CANCER` (China, 1 site; 241 pediatric patients, 252 visits, 4 cancer types) | 100.00% | 41.64% | 52.40 | 21.55 | 46.02 | Highest numerical ECQ and BCQ; differences over the strongest LLM baseline (`Protocolos-Clinicos-BR`: ECQ 20.67, BCQ 44.39) were nonsignificant. |
| `BRATECA` (Brazil, 10 sites; 47 patients, 114 visits, 4 medication-proxy groups) | 100.00% | 100.00% | 48.19 | 48.19 | 64.44 | Highest ECQ and second-highest BCQ (`DeepSeek-R1` achieved 47.29 ECQ / 68.76 BCQ; nonsignificant). Cohort membership used medication proxies and medication actions only. |
| `eICU-CANCER` (additional US robustness; 366 tasks across 83 patient clusters; Supplement §S11) | — | — | — | 41.40 | 58.56 | 95% patient-cluster bootstrap CIs: ECQ `[38.55, 44.24]`, BCQ `[55.65, 61.34]`, outperforming `Protocolos-Clinicos-BR` (16.45 / 37.66) and `DeepSeek-R1` (9.37 / 25.30). Supplement §S11 (Table S10) reports ECQ and BCQ only. |

### Comparison with agentic and longitudinal baselines (rebuttal / revision)

Under the same evaluation protocol, additional comparisons evaluated an agentic
baseline (`Codex`) and a longitudinal oncology baseline (`CliCARE`) across all
three primary cohorts (reported as TVR / ECQ / BCQ, higher is better):

| Model | `MIMIC-IV-CANCER` (TVR / ECQ / BCQ) | `PIC-CANCER` (TVR / ECQ / BCQ) | `BRATECA` (TVR / ECQ / BCQ) |
| --- | ---: | ---: | ---: |
| `Codex` | 54.00 / 25.80 / 50.70 | 35.00 / 11.16 / 33.37 | 56.00 / 23.98 / 48.53 |
| `CliCARE` | 63.50 / 30.64 / 54.83 | 44.50 / 14.24 / 37.23 | 53.00 / 22.54 / 47.19 |
| **Gelato** | **100.00 / 39.10 / 56.19** | **100.00 / 21.55 / 46.02** | **100.00 / 48.19 / 64.44** |

Across the three cohorts, Gelato outperformed `CliCARE` by a mean of `+13.81`
ECQ and `+9.13` BCQ points.

### Metrics and scoring

- **Temporal truncation and knowledge basis (Supplement §S1; rebuttal):** at
  each decision point $t$, patient inputs include only events available at or
  before $t$ to prevent future-information leakage. Because privacy-preserving
  date shifting in public EHR datasets (such as MIMIC-IV) obscures original
  calendar dates, external knowledge uses evaluation-time knowledge uniformly
  across Gelato and all baselines; Gelato retains evidence effective-date and
  publication-date metadata to support temporal validity filtering when true
  decision dates are available.
- **TVR (Technical Validity Rate):** patient-macro-averaged rate of parseable,
  schema-valid outputs; schema-valid abstentions count toward TVR while
  contributing zero to ECQ and BCQ.
- **ECQ (Expected Clinical Quality) and BCQ (Balanced Coverage-Quality):**
  valid, clinically evaluable actions are scored on four 0–4 dimensions
  (clinical appropriateness, case relevance, perceived safety, actionability;
  weighted mean multiplied by 25 to give $B_i \in [0, 100]$) by three blinded
  LLM judges (`GPT-5.6-Luna`, `DeepSeek-V4-Pro`, `Gemini-3.6-Flash`; three-judge
  `ICC = 0.744`, mean inter-judge `SD = 15.30 / 100`), with judge-specific
  patient-level estimates averaged. ECQ averages validity-weighted quality
  across all decision opportunities per patient cluster; BCQ is the harmonic
  mean of valid-action coverage (VAC) and conditional clinical quality (CBQ).
  See [Research methodology](research-methodology.md) for metric definitions.

### Ablation study

Removing any of the three core components reduced ECQ and BCQ across all three
primary cohorts while TVR remained 100.00% (Main paper Table 3; Supplement §S5):

| Variant | MIMIC ECQ / BCQ | PIC ECQ / BCQ | BRATECA ECQ / BCQ |
| --- | ---: | ---: | ---: |
| w/o Incremental State Tracking | 24.53 / 49.70 | 17.49 / 41.96 | 41.34 / 52.12 |
| w/o Evidence Base | 26.98 / 53.20 | 18.72 / 42.94 | 38.55 / 53.50 |
| w/o S&J Deliberation | 30.88 / 55.89 | 18.80 / 43.44 | 43.27 / 58.96 |
| **Full Gelato** | **39.10 / 56.19** | **21.55 / 46.02** | **48.19 / 64.44** |

In a separate matched same-run analysis holding patient state, evidence context,
and initial candidate proposals fixed across 350 tasks from 200 cases
(Supplement §S6), safety- and jurisdiction-aware deliberation and revision
increased ECQ by `+3.646` points (95% CI `[3.088, 4.212]`, $p = 0.0002$;
patient-clustered bootstrap with 10,000 replicates), with positive gains in all
four cohorts.

### Broad-to-local ordering and counterfactual jurisdiction check (rebuttal / revision)

- **Broad-to-local vs. early-local ordering (paired eICU study):** holding
  inputs, state, and retrieval settings constant, constraining candidate
  generation early to local requirements (`Early-local`) reduced all three
  metrics relative to `Broad-to-local`:

  | Strategy | TVR $\uparrow$ | ECQ $\uparrow$ | BCQ $\uparrow$ |
  | --- | ---: | ---: | ---: |
  | `Early-local` | 84.90 | 60.88 | 77.19 |
  | **`Broad-to-local`** | **95.06** | **64.19** | **78.92** |

- **Controlled cross-jurisdiction counterfactual case:** for a real U.S.
  chronic lymphocytic leukemia (CLL) patient treated with venetoclax
  monotherapy, changing only the target jurisdiction (`US -> EU`) across three
  runs caused Gelato to retain or conditionally retain treatment under U.S.
  rules while deferring it in all EU runs due to missing `TP53` status,
  aligning with broader FDA vs. stricter EMA eligibility requirements.

### Human, expert, efficiency, and traceability audits

- **Deterministic validity audit (Supplement §S8.1):** across 105 stratified
  outputs adjudicated by two human reviewers, deterministic labels achieved F1
  of `0.988` for technical validity ($T$) and `0.986` for clinical evaluability
  ($V$).
- **Designed S&J constraint challenge (Supplement §S8.2):** full deliberation
  achieved exact final handling on `33/38` items (`86.8%`, Wilson 95% CI
  `72.7–94.2%`), addressed `19/19` predefined constraints with `0/19` unresolved
  and `0/7` observed major safety violations, and significantly outperformed the
  no-deliberation ablation (Holm-adjusted exact McNemar $p = 0.0198$; three-expert
  Fleiss' $\kappa = 0.712$).
- **Oncologist–judge alignment (Supplement §S8.3; rebuttal):** three
  experienced oncologists independently scored a stratified `10.02%` sample
  (`223/2,225` valid recommendations across 49 strata) with system identities
  blinded; mean LLM-judge scores correlated strongly with aggregated expert
  ratings (Spearman's $\rho = 0.78$, 95% CI `[0.70, 0.84]`, $p < 0.001$). On
  the 0–4 rubric scale, group-median oncologist and LLM-judge scores differed
  by at most 1 point on `76.2%` of clinical-appropriateness ratings (`MAE = 1.01`)
  and `74.9%` of safety ratings (`MAE = 0.99`).
- **Offline resource profile (Supplement §S9; rebuttal):** across 200 offline
  cases, full Gelato averaged `123,799` tokens/case (`$0.17437`/case), mean
  latency `150.63 s` (p50 `127.45 s`, p95 `201.16 s`), and `31.90`
  responses/case, with zero final technical failures after retries.
- **Structural evidence traceability (Supplement §S10):** all `200/200` audited
  final reports contained an evidence receipt; `588/593` (`99.16%`) final
  actions retained at least one knowledge reference; `175/176` (`99.43%`) unique
  references resolved to frozen evidence objects; and all `163/163` stored
  document hashes verified offline.

## Public repository scope vs. paper artifacts

The AAAI-27 study configuration used access-controlled retrospective EHR cohorts
(MIMIC-IV, PIC, BRATECA, eICU), remote LLM inference (`GPT-5.4`, temperature 0),
three source-scoped WeKnora document stores, and controlled DeepXiv live
literature retrieval (Supplement §S4.4 and §S14).

This public repository (`v0.1.0-research-preview.1`) distributes the TypeScript
agent architecture, closed schemas, governed tool contracts, safety/verification
stages, and a deterministic, no-network two-case synthetic demonstration.
Access-controlled clinical cohorts and third-party guideline corpora remain
external to the repository (see [Data governance and privacy](data-governance.md)).

## Citation

Use the structured metadata in [CITATION.cff](../CITATION.cff) or the BibTeX
entry in [README.md](../README.md#citation).
