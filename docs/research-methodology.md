# Research methodology

Gelato's public repository verifies engineering properties of evidence-governed
agent workflows, while the accompanying AAAI-27 paper reports retrospective
offline benchmark evaluations on access-controlled oncology cohorts. See
[AAAI-27 paper and retrospective evaluation](paper.md) for the paper's
aggregate results, ablations, and expert-alignment audits.

## Engineering evaluation unit (public repository)

A runtime run is a sequence of immutable, referenced artifacts: governed
evidence, locked patient state, candidate package, safety review, revised
candidate, final verification, and clinician-review package. Contract tests
assess schema closure, provenance, digest stability, ref resolution, failure
behavior, and whether information crosses an unauthorized visibility boundary.

## Retrospective study protocol (AAAI-27 paper)

In the AAAI-27 study, longitudinal EHR trajectories are segmented into
patient-time decision opportunities using dataset-specific event and time rules
so that inputs contain only clinical information observed at or before decision
point $t$ (Supplement §S1). Each opportunity targets next-step medication
and/or diagnostic-test recommendations applicable to the target jurisdiction.

Metrics are aggregated at the patient-cluster level:

- **Technical Validity Rate (TVR):** patient-macro-averaged percentage of
  parseable, schema-valid outputs ($T_i = 1$), including schema-valid
  abstentions.
- **Valid-Action Coverage (VAC) and Conditional Clinical Quality (CBQ):** VAC
  measures the patient-macro-averaged rate of clinically evaluable actions
  ($V_i = 1$); CBQ averages rubric scores $B_i \in [0, 100]$ (four 0–4
  dimensions—appropriateness, case relevance, perceived safety, and
  actionability—aggregated as a weighted mean multiplied by 25) over valid
  actions.
- **Expected Clinical Quality (ECQ) and Balanced Coverage-Quality (BCQ):** ECQ
  averages validity-weighted quality ($V_i B_i$) across all decision
  opportunities per patient cluster; BCQ is the harmonic mean of VAC and CBQ.
  Three blinded LLM judges score valid actions independently (`ICC = 0.744`,
  mean inter-judge `SD = 15.30 / 100`), with a stratified 10.02% subset audited
  by three blinded oncologists.

### Temporal basis of external knowledge

While patient trajectories are strictly truncated at decision point $t$,
public retrospective EHR cohorts (such as MIMIC-IV) apply privacy-preserving
date shifting that obscures original calendar dates. Accordingly, the AAAI-27
study evaluates current (evaluation-time) external knowledge uniformly across
Gelato and all baselines, while Gelato's governed knowledge schema retains
effective-date and publication-date metadata so temporal validity filtering
can be enforced when true calendar decision dates are available.

## Public reproducibility fixture

The public demo contains two handcrafted, fully fictional cases. It is intended
to verify installation, deterministic file loading, field visibility, and the
mandatory safety notice. It is not a clinical benchmark and contains no
expected treatment, hidden label, performance target, or evaluation oracle.

## Interpreting results

Passing repository tests supports only the tested engineering claim, and the
AAAI-27 retrospective evaluation assesses offline decision-support outputs
rather than prospective clinical outcomes. Neither establishes clinical
deployability, generalizability across unstudied sites, fairness, calibration,
regulatory compliance, or production readiness. Any study using real-world data
requires an approved protocol, lawful data access, an institution-specific
threat model, independent clinical review, predefined metrics, and transparent
reporting of failures.
