# Designing discriminating experiments

Use this reference for pH, ionic strength, competitor, addition-order, fractionation, sterilization, redox, and orthogonal characterization experiments.

## Design from rival predictions

Before selecting treatments, write two or more competing claims and a result pattern that favors each. A useful contrast changes one explanatory dimension without unintentionally changing total mass, pH, ionic strength, speciation, redox, or sample history. Perfect matching may be impossible; identify residual confounding and add a diagnostic control.

Specify:

- units and denominator for each readout (DOC, total DOM mass, metal mass, solid mass, pore volume);
- measured dissolved and solid/DOM-associated pools where feasible;
- metal transformation/speciation readouts for redox-active elements;
- reagent blanks, procedural controls, analytical recovery, detection limits;
- independent biological/technical replication appropriate to the variation being tested;
- primary and secondary endpoints selected before inspection;
- equivalence/practical-effect threshold, uncertainty, and decision rule;
- prespecified check for artifacts and whether a failed control invalidates that arm.

Use equilibrium and kinetic language correctly. An endpoint difference can involve rates as well as affinity. Match contact time and, when claims concern binding strength, measure progress to a justified equilibrium or fit a kinetic model with identifiability checks.

## Treatment families

### pH series

**Discriminates:** protonation/speciation, hydrolysis, mineral surface charge, ligand ionization, precipitation/dissolution, and pH-sensitive optical artifacts.

**Design:** use overlapping pH values around relevant pKa/phase boundaries; choose minimal buffer with verified low metal binding and low DOM interaction; match ionic strength across pH; record final pH after reaction.

**Controls/readouts:** no-DOM, no-metal, metal-only, DOM-only, reagent/buffer blanks; dissolved, solid, and DOM-associated mass; metal speciation or precipitation check where needed. Acid/base dosage histories must match.

**Limit:** pH inevitably changes several variables. A monotonic trend alone cannot assign it to one functional group.

### Ionic-strength series

**Discriminates:** electrostatic outer-sphere associations from mechanisms less sensitive to screening, although both can have some ionic-strength dependence.

**Design:** use a chemically inert background electrolyte over a justified range; avoid counterions that complex the target metal (for example, Cu chemistry makes chloride choices consequential); keep pH and ligand protonation under control; use thermodynamic activity when extrapolating to zero ionic strength.

**Controls/readouts:** matched metal-only and DOM-only blanks; association/partitioning, aggregation/size, zeta/electrophoretic evidence only as secondary; mass balance.

**Limit:** ionic strength alters double layers, aggregation, mineral exchange, activity coefficients, and sometimes DOM conformation. Specific-ion and activity corrections must be consistent with the chosen electrolyte.

### Competitor/ligand tests

**Discriminates:** whether a proposed DOM interaction can be displaced or blocked by a competitor with known chemistry, versus mechanisms insensitive to that competition.

**Design:** choose competitors with characterized speciation and competing equilibria; compare across matched competitor concentration and ionic strength; model expected binding/spooling rather than assuming zero binding; include competitor-only and target-metal controls.

**Controls/readouts:** free/dissolved target metal, competitor fate, pH, precipitation, DOM recovery, and time-matched controls.

**Limit:** competitor binding alters many equilibria and can form ternary complexes or precipitate. Displacement supports competition among accessible pools; failure to displace can reflect kinetic traps, site heterogeneity, precipitation, or a different inaccessible pool.

### Addition order and sequential contact

**Discriminates:** path dependence, pre-equilibrated mineral–DOM or metal–mineral pools, slow exchange/aging, and steric or surface-mediated access.

**Design:** compare DOM–metal then mineral, metal–mineral then DOM, DOM–mineral then metal, and a simultaneously added arm with identical final totals and matched timing schedule. Include all binary arms.

**Controls/readouts:** complete mass balance over time; mineral dissolution; DOM adsorption/desorption; metal speciation; appropriate equilibration-time series.

**Limit:** order effects show path dependence, not which molecular bond is formed. Fast or irreversible transformations can lock in the first state.

### Size/polarity fractionation and recombination

**Discriminates:** whether the metal-active material co-separates with a defined optical/size/polarity window and whether the effect survives reconstruction.

**Design:** recover each fraction, measure DOC and metal mass, normalize to starting mass, match pH/ionic strength, and include unfractionated control, fraction-only controls, and recombined fractions. Use membrane/sorbent blanks and recovery checks.

**Controls/readouts:** carbon and metal recovery; possible redistribution during filtration/dialysis/sorption; composition of fractions; replicate fractionation.

**Limit:** “small/large” or “hydrophobic” is an operational assignment, not a compound identity. Recombination may not reproduce altered conformations.

### Sterility/microbial contrasts

**Discriminates:** biological transformation or exudate production from abiotic chemical redistribution.

**Design:** compare live, killed, cell-free, and appropriate sterile media controls. Define whether “sterile” means no cultivable cells or verified absence of activity. Avoid confounding sterilization treatment with biology.

**Controls/readouts:** DOC/DOM composition, pH/Eh, dissolved gases/nutrients, metal speciation and mass balance, microbial viability/activity, residual biomass or lysate.

**Limit:** filtration, autoclaving, gamma irradiation, antibiotics/azide, and cell lysis alter DOM and metal chemistry. No sterilizing method is a neutral biological switch; include treatment controls.

### Redox controls

**Discriminates:** oxidation-state conversion, redox-active Fe/Mn/S cycling, oxygen exposure, and redox-dependent association or mineral transformation.

**Design:** define the target Eh/pO2 state, pre-equilibrate, use headspace/containment suited to the timescale, monitor Eh/pH and oxidant/reductant inventories, and compare operationally matched oxic/anoxic arms plus chemical or biological controls.

**Controls/readouts:** Fe(II)/Fe(III), Mn, S species, target-element oxidation state when relevant, dissolved/solid mass, DOM optical/molecular changes, reagent blanks, contamination checks.

**Limit:** Eh is an operational indicator, not a thermodynamic proof that a couple is at equilibrium. Redox manipulation changes mineral, DOM, metal, and microbial chemistry together.

### Orthogonal structural or speciation test

**Use when:** proxy and perturbation evidence cannot distinguish direct ligand environment, oxidation state, or binding mode.

**Design:** state the hypothesis, required element(s), concentration, measurement window, averaging scale, calibration/model, and whether conditions can be preserved in situ. Pair with bulk mass balance rather than substituting for it.

**Limit:** characterize only the selected element/population under the measurement conditions. Absence of a fit, major component, or signal outside the detection window is not absence of the mechanism in all pools.

## Interpretation patterns

Treat patterns as joint constraints:

| Rival pair | More informative combination |
| --- | --- |
| Specific DOM complexation versus electrostatic association | pH effect + ionic-strength effect + competitor response + matched DOM/mineral controls; still model binding where possible |
| Direct metal–mineral sorption versus DOM-mediated association | Addition-order contrasts + DOM and metal mass balance + dissolved/complexed metal + surface/mineral characterization; do not infer only from “more retained metal” |
| Bulk affinity difference versus access/kinetic limitation | Time series reaching plateau/kinetics with identifiability checks + size/aggregation monitoring + matched ratios |
| Abiotic redistribution versus microbial mediation | Sterilization-method controls + activity/biomass + chemical speciation + treatment-matched DOC |
| Aromatic/UV-active fraction versus a specific donor | EEM/FTIR/MS results remain operational unless selective labeling/model compounds/direct spectroscopy provide site-specific constraints |
| Compositional transformation versus selected ionization/processing | Replicate extraction/ionization, complementary polarity, isotope labeling or targeted analysis, blanks and recovery; mass-difference networks alone are insufficient |

Conflicting signals are often the most useful result. Do not choose the treatment arm that supports the preferred narrative; explain which conflict a control attributes to speciation, aggregation, recovery, kinetics, or a changed rival.

## Experiment table fields

| Priority | Discriminating question | Rival predictions | Treatment/control and matched variables | Readouts/mass balance | Decision rule | Artifacts/feasibility |
| --- | --- | --- | --- | --- | --- | --- |

Rank experiments by the number of consequential rivals separated per unit cost/risk. Give the smallest informative next experiment first. If sample, analytical access, or baseline conditions are unknown, state conditional choices rather than an over-specified protocol.
