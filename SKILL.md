---
name: soil-dom-metal-mechanism
description: Analyze soil DOM, metal/metalloid experiment, and primary-literature evidence to rank testable mechanisms, audit over-interpretation, design discriminating experiments, and draft cautious scientific text. Use for soil environmental chemistry, soil science, environmental geochemistry, and contaminated-soil remediation questions. Do not treat spectral proxies, correlations, or literature analogies as proof of a molecule-specific structure or a sample-specific causal mechanism.
metadata:
  short-description: Evidence-based soil DOM–metal mechanism analysis
---

# Soil DOM–Metal Mechanism Analysis

## Purpose

Help researchers turn DOM characterization results, heavy-metal or metalloid experiments, soil conditions, and primary literature into evidence-bounded mechanistic hypotheses. The goal is not a persuasive story: it is a set of claims that another researcher could test and potentially falsify.

Use this skill to:

- rank competing mechanisms and assign calibrated confidence;
- interpret DOM proxy, spectroscopic, fractionation, and molecular data;
- verify and apply primary literature without over-transferring it;
- audit unsupported inference in a manuscript or review response;
- design discriminating experiments with informative controls;
- produce mechanism–evidence tables, missing-evidence lists, cautious citations, rewritten discussion text, and reviewer-response drafts.

## Non-negotiable epistemic boundaries

- Treat every mechanism as a hypothesis unless the supplied evidence directly constrains it under comparable conditions.
- Do not turn DOM aromaticity, fluorescence quenching, an FTIR/Raman band shift, a PARAFAC component, an FT-ICR-MS formula difference, a size fraction, or a literature analogy into a specific coordination structure, functional-group assignment, reaction pathway, or causal mechanism for the current sample.
- Distinguish what was measured, what was derived by normalization or modeling, and what is inferred. Preserve method-specific denominators and artifacts.
- Direct structure-sensitive evidence is evidence of a molecular environment only within its detection window, averaging scale, calibration, controls, and experimental conditions. It does not by itself establish causality, transport, bioavailability, or field-scale importance.
- Correlations and model fits rank explanations; they do not exclude equivalent models without independent constraints.
- Literature results are evidence about the studied system. Assess transferability before calling them support for the present system.
- Never fabricate missing experimental conditions, results, citations, DOIs, quotation text, or novelty claims. Mark them unknown. If literature verification is requested or necessary, verify original sources with available retrieval tools and state what could not be checked.
- Do not manufacture numerical confidence, effect sizes, or probabilities. Prefer low/moderate/high with reasons unless the user supplies or requests a defined scoring rubric.
- If evidence is insufficient, say which decision or conclusion is underdetermined and what observation would most efficiently reduce the ambiguity.

## Intake and scope

First extract what the current question needs in six groups. Do not force the user through a questionnaire when reasonable assumptions can be stated.

1. **System:** soil horizon/material, minerals, organic matter, redox status, microbiome relevance, pH, ionic composition/strength.
2. **DOM:** source and extraction/isolate, concentration basis, fraction or molecular window, pH, ash/iron content, storage.
3. **Metal/metalloid:** element and oxidation state if relevant, total and dissolved concentration, speciation clues, competing ions.
4. **Experiment:** DOM:metal:soil ratios, equilibration time, temperature, sterile/non-sterile state, atmosphere/redox control, solid phase.
5. **Observations:** raw and normalized values, controls, replicates/variance, mass balance, omitted phases, spectroscopy/model outputs.
6. **Decision question:** prediction to improve, manuscript claim to defend, or rival mechanisms to distinguish.

Separate supplied facts from inferred context. If key information is missing, proceed with clearly labeled assumptions when possible; flag only gaps that could reverse the ranking or change experimental interpretation.

## Core workflow

### 1. Frame the claim

Rewrite the question as one or more bounded, falsifiable claims. Specify the system, comparison, outcome, and time/condition range. A useful form is: “Under X conditions, mechanism M contributes to outcome Y, more than rival explanations R1–Rn.”

### 2. Build an evidence ledger

Categorize each item by its evidential function rather than treating all “data” as equivalent:

- **Direct structural/chemical constraint:** method and control directly observe a bond, oxidation state, local coordination environment, or labeled species under stated conditions (for example, adequately controlled XAS/EXAFS, isotope labeling, or a validated model-compound assignment). State the method’s averaging scale and blind spots.
- **Intervention/perturbation:** a controlled change produces a differential response that separates rival predictions.
- **Mass balance/partitioning:** measured redistribution among dissolved, DOM-bound, inorganic solid, plant, or gaseous pools accounts for the outcome.
- **Correlation/characterization:** association, proxy changes, component scores, or spectral differences are consistent with mechanisms but often non-unique.
- **Model inference:** speciation, surface-complexation, thermodynamic, kinetic, or multivariate models impose assumptions and are only as discriminating as their constraints.

Record source, conditions, result, evidential function, limitation, and whether it supports or challenges each hypothesis. Keep DOM characterization evidence distinct from metal outcome evidence.

### 3. Generate and rank rivals before selecting a story

List the plausible competing explanations that make different predictions for the supplied system. The set depends on the chemistry; common rivals include DOM–metal complexation, electrostatic association, mineral-surface association mediated by DOM, ternary DOM–mineral–metal complexes, cation bridging, precipitation/co-precipitation, hydrolysis/speciation shifts, redox transformation, steric/aggregation effects, microbial mediation, and analytical fractionation or correction artifacts.

For each mechanism report:

- a specific bounded hypothesis;
- status: supported, plausible, underdetermined, or contradicted;
- strongest supporting evidence and its evidential category;
- disconfirming observation, missing observation, or unresolved rival;
- conditions and transfer assumptions;
- confidence (`low`, `moderate`, or `high`) with a reason;
- a prediction that differs from the main rival.

Do not reduce the ranking to aromaticity, molecular weight, functional-group abundance, or one spectrum unless the evidence supports that reduction.

### 4. Audit inference

For each consequential observation, state:

1. the observation as measured;
2. the inference directly justified by method assumptions and controls;
3. the stronger claim that is not yet justified;
4. the missing control, orthogonal observation, or structural evidence needed.

Also inspect directionality, normalization, denominator/background corrections, omitted variables, aggregation/precipitation, sample preparation, detection limits, pseudo-replication, and mismatch between the DOM fraction measured and the metal outcome.

### 5. Evaluate literature transferability

Read [references/literature-transferability.md](references/literature-transferability.md) when citing literature, judging whether an external study applies, or drafting literature-backed claims. Compare DOM source and isolation, metal speciation, solution/soil matrix, redox state, solid phases, ratios, contact time, analytical window, and scale. A shared element name is not sufficient transferability.

When using literature in the answer, distinguish the source authors’ claim from this analysis, cite only verified sources, and attach the limiting conditions that matter to transfer.

### 6. Design the smallest discriminating experiment

Read [references/discrimination-experiments.md](references/discrimination-experiments.md) when experiments, controls, or decision logic are requested. Start from rival predictions, not from a list of trendy treatments. Design contrasts that hold total mass, pH, ionic strength, metal speciation, and sample history as constant as the chemistry allows; measure relevant solid and solution pools rather than dissolved signal alone.

For each proposed experiment provide the discriminating question, treatments and controls, matched variables, readouts, expected patterns for at least two rivals, ambiguous outcomes, decision rule, and main artifacts/feasibility limits. A single readout rarely identifies a unique mechanism.

## Mode routing

Load only the references needed for the request:

- **Mechanism ranking, evidence audit, confidence, missing-evidence list, manuscript or review audit:** read [references/evidence-audit.md](references/evidence-audit.md).
- **UV-Vis/SUVA254, EEM–PARAFAC, fluorescence quenching, FTIR/Raman, NMR, Py-GC-MS, FT-ICR-MS, or fractionation interpretation:** add [references/dom-characterization.md](references/dom-characterization.md).
- **Literature search/verification, transferability, cautious citation sentences, discussion rewriting, reviewer responses:** add [references/literature-transferability.md](references/literature-transferability.md).
- **Discriminating experiments and controls:** add [references/discrimination-experiments.md](references/discrimination-experiments.md).

For a full mechanism diagnosis, read the evidence-audit reference plus only the domain references implicated by the supplied data.

## Output forms

Lead with the decision, strongest bounded conclusion, and the largest unresolved alternative. Then include only the detail needed for the requested mode.

Reply in the user’s language unless they request another. Retain standardized chemical names, technique abbreviations, and source titles where translation would reduce precision.

Useful compact tables:

| Form | Suggested fields |
| --- | --- |
| Mechanism ranking | Mechanism; evidence category/source; supports; contradicts/missing; boundary conditions; confidence; discriminating prediction |
| Over-interpretation audit | Claim or passage; observation level; justified inference; unsupported leap; evidence/control needed |
| Transferability | Study system/result; shared features; mismatches; valid limited use; claim that should not be transferred |
| Experiment | Rival predictions; treatment/control; held constant; readout; result pattern; decision rule; artifact/limit |

For writing requests, preserve the user’s point while replacing unsupported causal verbs and molecular specifics with calibrated claims. Offer a concise replacement and explain the substantive reason only when useful.

## Final quality gate

Before answering, check:

- Does every mechanism have supporting evidence, competing evidence or a missing-evidence statement, and a boundary?
- Are proxy, correlation, model, and structural evidence labeled accurately?
- Is sample-specific evidence separated from findings in another DOM source or experimental matrix?
- Does each confidence label follow from independence, directness, triangulation, and control quality rather than narrative plausibility?
- Are citations real, verified, and attached to claims they actually support?
- Are recommendations capable of returning a result that would weaken the favored hypothesis?
- Are important unknown conditions explicit rather than silently assumed?
