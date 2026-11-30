# aegis-safe

**Multimodal biological origin attribution.**

A proposed Python package for comparing biological samples against documented reference collections using genetic, chemical, and physical evidence.

> **Status: research and planning.** The package, API, and attribution capabilities described below are planned and have not been implemented or validated.

[Overview](#overview) · [Planned capabilities](#planned-capabilities) · [Evidence](#evidence) · [Usage](#installation-and-usage) · [Scope](#scope) · [License](#license)

## Overview

aegis-safe aims to help human analysts assess where a biological sample could have originated. Given measured evidence and a reference collection with documented source labels, the intended package would rank plausible sources, explain the supporting evidence, and leave cases unresolved when the measurements cannot distinguish them.

The central research question is whether combining independently measured evidence improves attribution beyond strong single-modality and conventional integration methods—particularly when measurements are incomplete or the true source is absent from the reference collection.

## Planned capabilities

- **Reference-based comparison:** compare a sample with documented reference samples.
- **Multimodal evidence integration:** combine genuinely paired measurements across evidence categories.
- **Evidence explanation:** show how individual measurements support or disagree with a candidate ranking.
- **Incomplete-evidence handling:** evaluate cases with missing measurements or an unrepresented source.
- **Uncertainty and abstention:** communicate limits and return an unresolved result when support is insufficient.
- **Reproducible evaluation:** compare against single-modality and conventional integration baselines while accounting for preparation and acquisition effects.

## Evidence

| Category | Example measurements |
| --- | --- |
| Genetic | Genomes, metagenomes, and sequence features |
| Chemical | Mass spectra, metabolomics, proteomics, isotopes, and composition profiles |
| Physical | Microscopy, morphology, and measured material properties |

Measurements should come from the same physical sample or documented aliquots of the same preparation. A property predicted from sequence does not count as an independent measurement. Agreement between assays must also be examined for shared preparation, instrument, and batch effects.

## Installation and usage

There is no installable release or public API yet. Installation instructions and runnable examples will accompany an implementation.

The intended workflow is:

1. Define the source label and assemble a documented reference collection.
2. Link measured evidence to samples and record preparation and acquisition metadata.
3. Compare a query sample with the reference collection.
4. Review candidate rankings, supporting evidence, uncertainty, and unresolved outcomes.

## Scope

The preferred target is the **documented producer or facility of the physical material**. Design provenance, supplier history, environmental collection site, and preparation category are distinct targets; each requires appropriate labels and a separately stated interpretation.

The intended outcome is a reproducible Python package for analyst support. Its scientific claims will depend on the available measurements, provenance records, and independent evaluation.

## License

A project license has not yet been selected. Any future third-party data or model integrations will remain subject to their respective licenses and reuse conditions.
