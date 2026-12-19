---
name: crisp-dm
description: "Run a data science, analytics or ML project through the CRISP-DM lifecycle: scoping, data understanding, prep, modeling, evaluation, deployment, with phase gates."
---

# CRISP-DM for data projects

CRISP-DM (CRoss Industry Standard Process for Data Mining) is a six-phase, business-first lifecycle for data work. Use this skill whenever a request is a data project rather than a one-off query: building a model, an analysis meant to drive a decision, a dashboard backed by a pipeline, a signal or sensor ML pipeline, or a stakeholder-driven predictive project.

## How to use this skill

1. **Locate the project.** Before doing work, figure out which phase the user is in. If they jump straight to modeling with no stated objective or success criteria, briefly back up to Phase 1. Don't block them; ask the 2-3 missing questions while you start.
2. **Work one phase at a time.** Finish a phase's tasks, run the phase gate, then move on. Go backwards whenever a later phase shows a gap. CRISP-DM is meant to loop; it is not a strict waterfall.
3. **Start with a thin vertical slice.** On the first pass, take a minimal version through all six phases end to end: a small data subset, a baseline model, a simple evaluation, a rough deployment such as a script or notebook. Then improve in later cycles. Aim for "good enough, then iterate," not "perfect before moving on."
4. **Lay out trade-offs at every gate.** When a phase ends with a choice (which data to drop, which model family, deploy vs. iterate), list the options with their pros and cons before you commit.
5. **Document enough, not too much.** Keep one running project log (template below). Write down decisions and reasons, not prose for its own sake.

## Four levels of abstraction

Use these to break work down:
- **Phase**: e.g., Data Preparation
- **Generic task**: a stable, complete task type, e.g., Data Cleaning
- **Specialized task**: a concrete case, e.g., Missing Value Handling
- **Process instance**: what was actually done, e.g., mean-impute numeric fields, mode-impute categorical fields

Record decisions at the process-instance level so the work can be reproduced.

---

## Phase 1: Business Understanding

Goal: tie the technical work to a real objective. Don't rush this phase; skimping here is a classic failure.

Tasks:
- **Determine business objectives**: what the stakeholder wants to accomplish and how *they* will measure success.
- **Assess the situation**: resources (data, compute, people, time), requirements, assumptions, constraints, risks and contingencies, cost vs. benefit.
- **Determine data mining goals**: turn the business goal into a technical target, e.g., "predict X within ±Y" or "classify Z with recall ≥ N." Set **technical success criteria** next to the business ones.
- **Decide output form and integration**: what the output looks like (report, dashboard, model API, embedded model, spreadsheet tool) and how it fits with existing systems.
- **Produce a project plan**: tools and technologies, plus a short plan for each phase.

Gate: Can you state the business objective, the technical target, both success criteria, and what the final output is? If not, stay here.

## Phase 2: Data Understanding

Goal: know what you have before you transform it.

Tasks:
- **Collect initial data**: identify the sources and load the data into the analysis environment.
- **Describe data**: format, record count, fields and types, units, sampling rate (for signals), time span.
- **Explore data (EDA)**: summary statistics, histograms and distributions, **univariate** analysis (each variable alone), **bivariate** analysis (pairs, correlations, target vs. feature), early relationships and hypotheses.
- **Verify data quality**: missing values, duplicates, outliers, noise, label problems, leakage risks, sensor drift or artifacts. **Write down every issue.**

Gate: Is the data enough to plausibly hit the Phase 1 target? If not, go back to Phase 1 to rescope, or get more data.

## Phase 3: Data Preparation

Goal: produce the final modeling dataset. This usually takes most of the effort (often cited as ~80%), so budget for it.

Tasks:
- **Select data**: choose rows, columns and sources. **Write down the reasons for each inclusion or exclusion.**
- **Clean data**: fix, impute or remove bad values; handle noise, anomalies and duplicates. This is usually the longest task.
- **Construct data**: derive new attributes (e.g., BMI from height and weight, or rolling statistics from a time series), aggregate, and engineer features.
- **Integrate data**: merge or join sources and align timestamps and keys.
- **Transform and format**: convert types (numeric strings to numbers), normalize or standardize, discretize where useful.
- **Reduce data**: feature selection, dimensionality reduction, sampling.

Rules: fit any learned transform (scalers, imputers, encoders) on training data only, to avoid leakage. Make prep a reproducible script or pipeline, not manual edits.

Gate: Is there one reproducible, documented dataset ready to model?

## Phase 4: Modeling

Goal: build candidate models and compare them.

Tasks:
- **Select modeling techniques**: match the technique to the task type:
  - *Prediction*: classification (categorical output) or regression (continuous output).
  - *Description*: clustering, pattern or association discovery.
  Always include a simple **baseline** (majority class, mean, linear or logistic model).
- **Generate a test design**: choose the train/validation/test split or cross-validation scheme *before* building. Use grouped or time-aware splits when records aren't independent (same subject, same machine, time series).
- **Build models**: train the candidates and record hyperparameters and settings.
- **Assess models**: rank the candidates against the test design, the technical success criteria and domain sense. Several models usually compete.

Gate: Does at least one model beat the baseline and plausibly meet the technical criteria? If not, go back to Phase 3 for features or Phase 2 for data.

## Phase 5: Evaluation

Goal: judge results against **business** criteria, not only technical metrics.

Tasks:
- **Evaluate results**: does the model meet the Phase 1 business success criteria? Which model, if any, should be approved?
  - Objective measures: error rate, precision/recall/F1, RMSE/MAE, AUC, rule confidence and support.
  - Model comparison: cross-validation across models on the same problem.
  - Error analysis: where and why the model fails (segments, edge cases, subjects).
  - Subjective measures: visualizations and a domain-expert sanity check.
- **Review the process**: look for skipped steps, leakage, wrongly done tasks or untested assumptions, and fix them.
- **Determine next steps**: deploy, run another iteration, or start a new project. Present the options with trade-offs.

Gate: Is there a clear deploy, iterate or stop decision with reasons?

## Phase 6: Deployment

Goal: get the result into use and close the project properly.

Tasks:
- **Plan deployment**: how the output reaches users (report, dashboard, scheduled job, API, on-device inference).
- **Plan monitoring and maintenance**: data drift checks, performance tracking, retraining triggers, ownership. CRISP-DM does not define post-project operations, so plan them explicitly.
- **Produce a final report and/or presentation**: objective, approach, results against criteria, limitations, recommendations.
- **Review the project**: a short retrospective on what worked and what to change next cycle.

---

## Project log template

Keep this as one markdown file (e.g., `CRISP_LOG.md`) in the project root and update it at each gate:

```markdown
# <Project name> — CRISP-DM log

## 1. Business Understanding
- Business objective:
- Business success criteria:
- Technical target / success criteria:
- Output form & integration:
- Constraints, risks, assumptions:
- Plan / tools:

## 2. Data Understanding
- Sources:
- Description (records, fields, types, span):
- Key EDA findings:
- Data quality issues:

## 3. Data Preparation
- Inclusion/exclusion decisions + reasons:
- Cleaning steps (process instances):
- Derived features:
- Integration / transforms:

## 4. Modeling
- Test design:
- Baseline:
- Candidates + settings:
- Assessment table:

## 5. Evaluation
- Results vs. business criteria:
- Error analysis:
- Process review findings:
- Decision (deploy / iterate / stop) + trade-offs:

## 6. Deployment
- Deployment plan:
- Monitoring & maintenance:
- Final report link:
- Retrospective:

## Iteration history
- Cycle 1 (thin slice): ...
```

## Pitfalls to watch for

- **Waterfall trap**: polishing each phase fully before touching the next. Prefer thin vertical slices.
- **Over-documentation**: nearly every task has a write-up step, so keep entries short.
- **Rushing Business Understanding**: technically good models that answer the wrong question.
- **Starting code too late**: CRISP-DM users can start coding last and miss implementation challenges. Get a rough end-to-end pipeline running early.
- **No stakeholder communication plan**: CRISP-DM doesn't define one. Share results with stakeholders at each gate.
- **Skipping monitoring**: a deployed model without drift checks quietly goes stale.
- **Not a project-management method**: for team projects, pair CRISP-DM with Kanban, Scrum or Data Driven Scrum to coordinate work.

## Modern additions

Where they fit, use git version control, reproducible environments, CI/CD for pipelines, and cloud or scheduled execution. CRISP-DM predates big data, so for very large or streaming data, add scalable storage and processing in Phases 2-3.

## Related frameworks (for context)

- **SEMMA** (SAS): Sample, Explore, Modify, Model, Assess. It has no Business Understanding or Deployment phase.
- **KDD**: Selection, Pre-processing, Transformation, Data Mining, Interpretation/Evaluation. It also leaves out business framing and deployment.

CRISP-DM's main advantage over both is that it starts with the business problem and ends with deployment.
