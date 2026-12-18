# Evidence audit and calibrated mechanism claims

Use this reference for mechanism ranking, over-interpretation review, missing-evidence lists, evidence tables, confidence statements, and manuscript discussion.

## Evidence functions

Classify each item by what inference it can support. The categories are complementary, not a simple ladder.

| Category | Typical evidence | What it can support | Main limits |
| --- | --- | --- | --- |
| Direct structural/chemical constraint | Controlled XAS/EXAFS, isotope labeling with verified mass/isotopic accounting, validated model-compound spectroscopy, direct separation/identification of a complex | Bonding, oxidation state, local coordination, or identity within the method window | Averaging, model/calibration ambiguity, matrix effects, selected subpopulation, ex situ change |
| Intervention | Matched perturbation such as ligand competition, pH/ionic-strength series, sequential addition, redox control | Differential causal contribution relative to tested rivals | Perturbation changes several equilibria; controls may be incomplete |
| Mass balance/partitioning | Closed-system recovery across dissolved, DOM-associated, solid, gaseous, and transformed pools | Redistribution and whether a proposed sink/source is quantitatively credible | Operation definitions, extraction recovery, unmeasured phases |
| Correlation/characterization | SUVA254, EEM–PARAFAC scores, FTIR shifts, molecular-formula change, size fractions, regression | Association or compatibility with a class of explanations | Non-unique molecular interpretation, confounding, detection/preparation bias |
| Model inference | Speciation, thermodynamic, surface-complexation, kinetic, PLS/regression, network models | Quantitative prediction conditional on model structure and parameters | Assumptions, identifiability, overfit, propagated uncertainty, alternatives |

EH/pH diagrams establish conditional stability or predominance, not which reaction occurred. A model’s goodness of fit does not independently validate its mechanism.

## Qualitative confidence rubric

Use the lowest label that honestly fits the totality of evidence. “High” should be uncommon.

- **High:** Converging direct and independent intervention/mass-balance evidence in an equivalent matrix constrains the favored mechanism, rules out the major rivals, and defines relevant boundaries. The key structural claim still stays within the method window.
- **Moderate:** Multiple partially independent lines reduce major rivals, or direct structural evidence exists under analogous conditions, but a decisive current-sample intervention or competing explanation remains unresolved.
- **Low:** One indirect modality, a correlation, a model selected post hoc, analogy from a different system, or incomplete accounting leaves several rivals plausible.
- **Contradicted/not supported:** A control, mass balance, speciation constraint, or incompatible timescale argues against the claim or prevents it from explaining the observed magnitude.

Independence matters: EEM fluorescence loss, a fluorescence-component correlation, and a Stern–Volmer model applied to the same EEM data are not three independent tests. Two wavelengths from one uncorrected spectrum do not provide orthogonal evidence.

If the user wants a numerical score, define the criteria, weights, missing-data rule, and uncertainty before scoring. Do not disguise a subjective score as a probability.

## Standard over-interpretation audit

For each material claim, fill the chain:

> **Observed:** what was actually measured.  
> **Justified provisional inference:** what follows with stated limits.  
> **Unsupported leap:** what the text asserts without discriminating evidence.  
> **Evidence needed:** the minimal orthogonal or controlling result that would reduce ambiguity.

High-frequency corrections:

- **SUVA254 increases** are consistent with more UV-active aromatic/unsaturated character in the absorbing fraction. They do not measure total aromatic carbon, identify donors, or show that “aromatic DOM” causes metal sorption. Iron/organic solutes, pH, molecular size, and composition affect absorbance.
- **Fluorescence quenching** shows a quencher-dependent reduction in emitted signal. Static complexation, dynamic quenching, ligand exchange, aggregation/precipitation, inner-filter/reabsorption effects, pH/speciation shifts, oxidation, and instrument correction artifacts can contribute. It does not distinguish inner- from outer-sphere binding or identify a ligand.
- **An FTIR or Raman shift** indicates a change in observed vibrational modes. It may be compatible with involvement or reorganization of a functional-group class, but overlapping bands, hydration/drying, counterion, baseline, pH, and conformational changes prevent a unique group–metal bond assignment.
- **A PARAFAC component** is an operationally defined, data-derived fluorescence signature, not a single molecule or necessarily one humic/fulvic substance.
- **FT-ICR-MS formula differences** describe detected ionizable compositions after ionization and processing. They do not identify neutral structures, isomers, absolute abundances, or a reaction pathway without controls and complementary evidence.
- **A molecular-weight fraction** is an operational fractionation window. Nominal size does not identify composition, and membrane/sorbent/aggregation artifacts can generate distinctions.
- **More extracted and/or more retained metal** needs a closed-system denominator. Metal redistribution, pH/speciation, mineral sorption, co-precipitation, and DOM loss must be considered separately.
- **A literature analogy** demonstrates possibility in another system. Transfer requires comparison of DOM, metal speciation, matrix, ratios, time, and scale.

## Rival-mechanism sweep

Do not add every item mechanically. Select rivals that are scientifically plausible and predict a different result in the present data.

- operationally defined DOM–metal complexation versus electrostatic outer-sphere association;
- DOM-mediated attachment to minerals/surfaces versus sorption of free metal directly to minerals;
- binary DOM–metal versus ternary DOM–mineral–metal complexes or cation bridging;
- precipitation/hydrolysis/polyoxometalate formation or co-precipitation versus complexation;
- acid/base-driven surface and speciation changes versus DOM ligand effects;
- redox transformation or Fe/Mn/S cycling versus unchanged metal speciation;
- microbial uptake/transformation/exudate production versus abiotic redistribution;
- steric protection, aggregation, and altered diffusion versus equilibrium affinity;
- real compositional change versus extraction, filtration, membrane, ionization, background, or normalization artifacts.

## Mechanism table fields

Use a compact table when the user asks for a full diagnosis:

| Mechanism hypothesis | Evidence function and source | Supports | Challenges/missing | Conditions and rivals | Confidence | Discriminating prediction |
| --- | --- | --- | --- | --- | --- | --- |

After the table, provide:

1. the claim that the current data can support;
2. the strongest recommendation that would be an overclaim;
3. the two or three evidence gaps that most affect the decision;
4. the lowest-cost next contrast, if appropriate.

## Calibrated wording

Choose verbs that match the evidence:

- direct bounded observation: “X was measured under Y”;
- compatible inference: “The result is consistent with M under …”;
- comparative ranking: “M currently explains more of the evidence than R because …”;
- unresolved attribution: “The present data do not separate M from R”;
- causal claim: reserve for an intervention or triangulated design that distinguishes alternatives, and state the scope.

Avoid unsupported phrases such as “proves,” “demonstrates the dominant mechanism,” “formed a stable aromatic–metal complex,” or “therefore aromaticity governs immobilization” unless the specific evidentiary burden is met.
