# DOM characterization: interpretation limits

Use this reference when the user supplies DOM proxy, spectral, mass-spectrometric, or fractionation data. Interpret the operation first, then the limited mechanistic relevance. Always record sample preparation, filters, pH, concentration, corrections, controls, and replicate variability when supplied.

## Method-by-method guide

### UV–Vis and SUVA254

- **Operation:** absorbance normalized by dissolved organic carbon concentration, commonly at 254 nm. It is an optical proxy dominated by aromatic/unsaturated chromophores.
- **Can support:** relative change in UV-active character of the measured absorbing pool; comparisons under consistent sample preparation.
- **Cannot establish:** total aromatic-C fraction, molecular identity, donor concentration, hydrophobicity alone, metal affinity, or a causal pathway.
- **Audit:** dissolved Fe/Mn and other inorganics, nitrate/nitrite, pH, colloids, filter cutoff, dilution, DOC denominator, instrument baseline, and compositional weighting. A higher bulk SUVA254 does not show which subfraction bound the metal.

### EEM, PARAFAC, fluorescence quenching, and lifetime data

- **EEM/PARAFAC:** summarizes excitation–emission landscapes. A validated component is a recurring data-defined optical signature; it is not a pure compound or automatically a respiration/terrestrial origin tracer.
- **Audit model:** blank/scatter subtraction, inner-filter and Raman normalization, split-half/random initialization stability, outlier handling, component number, loading interpretability, batch comparability, and whether components were validated in an independent set.
- **Quenching:** apparent fluorescence loss is compatible with binding and with dynamic quenching, ligand reactions, co-precipitation/aggregation, pH-dependent quantum yield, inner-filter/reabsorption, redox/oxidation, or correction errors.
- **Do not identify:** static versus dynamic, inner- versus outer-sphere complexation, carboxyl/phenolic specificity, stoichiometry, or a unique binding site from fluorescence decrease alone.
- **Stronger evidence:** corrected titrations across matched blanks; fluorescence lifetimes or independent modalities can separate some dynamic effects but still do not identify a bond. Fluorescence response is selective to fluorophores, not representative of non-fluorescent DOM.

### FTIR and Raman spectroscopy

- **Operation:** detects vibrational transitions after drying/preparation or in a measured optical window. Bands are classes of overlapping modes.
- **Can support:** a change in measured vibrational environment compatible with several transformations; relative intensity or shift under controlled conditions.
- **Cannot establish:** one metal–ligand bond, a unique functional group, or site occupancy from a peak shift.
- **Audit:** moisture/drying, KBr or substrate interactions, baseline normalization, normalization denominator, overlapping bands, peak picking, laser heating/fluorescence, pH/ionic strength, mineral residual, and whether shifts remain after matched non-metal controls.

### NMR

- **Operation:** reports nucleus-specific electronic environments; solution, solid-state, and derivatization choices change what can be observed.
- **Can support:** functional-group changes, mobility, or selective labeling patterns when peak assignments and controls are robust.
- **Cannot establish automatically:** connectivity, whole-DOM structure, minor binding populations, or quantitative bulk composition without suitable acquisition and relaxation control.
- **Audit:** quantitative acquisition, line broadening, overlap, exchange, paramagnetic metals, sample loss, relaxation/NOE assumptions, model-compound assignments, and representativeness.

### Pyrolysis–GC–MS

- **Operation:** observes thermal products, often with derivatization, from a heated aliquot.
- **Can support:** differences in thermally released fragments under a fixed, validated protocol.
- **Cannot establish:** parent macromolecule abundance or native DOM structure directly; pyrolysis can fragment or transform materials.
- **Audit:** temperature ramp, carrier/reactor effects, derivatization, compound identification confidence, response factors, residues, ion suppression, and relative rather than absolute quantitation.

### FT-ICR-MS

- **Operation:** detects ionizable formulas with very high mass resolution after extraction and ionization. Formula assignments and transformations are operationally reconstructed.
- **Can support:** compositional differences among detected formulas; candidate transformation networks when supported by controls and isotope/complementary evidence.
- **Cannot establish:** neutral structure or isomers, absolute molar abundance, total DOM composition, reactivity, bonding, or causation without independent data.
- **Audit:** positive/negative ESI and ion suppression, adducts, ionization efficiency, intensity-to-abundance assumptions, mass-error/formula filters, repeated formulas/isomers, filter and extraction losses, blank contamination, sample concentration and dilution, and statistical multiple testing.
- **Transformation networks:** mass differences alone are non-unique and can reflect source mixing, selective ionization, processing, or correlated formulas. Use matched controls, replicate reproducibility, isotopically labeled reactants where possible, and chemical plausibility.

### Size fractionation

- **Common operations:** filtration, ultrafiltration, dialysis, SEC/HP-SEC, XAD or other polarity/sorption fractionation.
- **Can support:** separation-dependent redistribution or differences across operationally defined windows.
- **Cannot establish:** a unique molecular-weight range or composition; nominal cutoffs are not sharp and calibration differs from natural DOM.
- **Audit:** aggregation/coiling, concentration polarization, membrane/sorbent adsorption and leakage, recovery, DOC and metal mass balance, competing exchange during filtration, ionic strength/pH, contact time, and whether fractions are recombined at matching mass.

### Metal-side characterization

Batch sorption, extraction, dissolution, fluorescence, and speciation comparisons need metal mass balance. For Cr, Fe, Mn, Hg, and other redox-active elements, total concentration is insufficient without oxidation-state or transformation evidence. For Cu, Pb, Cd, Zn, Ni, and similar cations, competing ions, DOM:metal ratio, pH hydrolysis, mineral adsorption, and precipitation/pre-dissolution paths must be considered. If XAS/EXAFS or another direct method is present, separate its measurement conditions from the batch outcome: spectral observation establishes neither temporal causality nor net field-scale contribution.

## Integration rules

1. Build a method ledger: operation, observable, conditional inference, main artifact, and whether it measures DOM or metal redistribution.
2. Never count a normalization, derivative, model fit, and the source spectrum as independent evidence.
3. Align fractions: a spectroscopic feature in bulk DOM cannot automatically explain a metal signal dominated by colloids, minerals, or a different size/polarity window.
4. Prefer within-method changes under controlled conditions over absolute cross-study comparisons. SUVA254, fluorescence units, FTIR intensity, and MS abundance are not directly comparable across instruments without harmonization.
5. Treat convergent evidence as stronger only when the methods have different selectivity and artifacts.

## Sentence patterns

- “The increased SUVA254 indicates a shift toward more UV-active material in the measured pool; it does not identify which fraction binds [metal].”
- “Quenching shows that [condition] changes the emitted signal. Because corrected inner-filter effects, aggregation, and dynamic quenching were not independently constrained, this result is compatible with association but does not distinguish binding modes.”
- “The FTIR shift is located in a region with overlapping bands. Its direction is consistent with reorganization involving the pooled band region, not uniquely with [specific functional group]–[metal] coordination.”
- “Higher formula-number overlap or mass-difference abundance in the detected FT-ICR-MS ions suggests compositional relatedness among ionized species; it does not resolve isomers, neutral pathways, or absolute amounts.”
