[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001448-blue)](https://doi.org/10.82901/nemar.nm001448)

# The Brain, Body, and Behavior Dataset (BBBD): Raw BioSemi EEG Recordings during Educational Videos

## Overview
This BIDS `raw` electroencephalography (`EEG`) dataset contains the raw BioSemi `.bdf` scalp EEG subset (**1158** continuous `.bdf` recordings totaling **92.04 hours** header-measured duration; sampling rates: 128 Hz; channel counts: 64; **2316** stimulus-synchronized events across `6` video-viewing tasks) from **149** participants across the five experiments of **The Brain, Body, and Behavior Dataset (BBBD)** (Madsen, Kuppa, & Parra, 2025).

## Upstream Source Citation & Rights
- **Upstream title**: The Brain, Body, and Behavior Dataset (BBBD): Multimodal Recordings during Educational Videos
- **Upstream creators**: Madsen, Jens, Kuppa, Nikhil, Parra, Lucas
- **Pinned dataset release**: DOI `10.5281/zenodo.24024314`, Version `1.2` (https://zenodo.org/records/24024314)
- **Primary dataset publication**: Madsen, J., Kuppa, N., & Parra, L. C. (2025). *The Brain, Body, and Behavior Dataset (BBBD): Multimodal Recordings during Educational Videos*. bioRxiv. https://doi.org/10.1101/2025.04.29.651259
- **Originating experimental study**: Madsen, J., & Parra, L. C. (2021). *Cognitive processing of a common stimulus synchronizes brains, hearts, and eyes*. PNAS, 118(5), e2016980118. https://doi.org/10.1073/pnas.2016980118
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`)

## Participant & Multi-Experiment Reconciliation
- Because `experiment1.zip` through `experiment5.zip` independently number participants within each experiment, participant identifiers are prefixed by experiment (`sub-exp1s*` through `sub-exp5s*`) so every real participant has a distinct BIDS `sub-` directory (`experiment` column recorded in `participants.tsv`).
- **Per-experiment breakdown (149 raw-EEG participants of 178 multimodal BBBD participants)**: Experiment 1: 0 EEG participants (of 27 total in experiment1.zip), Experiment 2: 30 EEG participants (of 31 total in experiment2.zip), Experiment 3: 29 EEG participants (of 29 total in experiment3.zip), Experiment 4: 43 EEG participants (of 43 total in experiment4.zip), Experiment 5: 47 EEG participants (of 48 total in experiment5.zip). (Any participants in `experiment1.zip`..`experiment5.zip` recorded solely with eye-tracking/peripheral physiology and without raw `eeg/*.bdf` files are omitted from this raw EEG BIDS tree and remain in the multimodal Zenodo archives.)

## What Was Converted vs. Omitted
- **Converted**: All **1158** raw top-level `sub-*/.../eeg/*.bdf` BioSemi EEG recordings (`92.04 h`), `*_channels.tsv`, `*_eeg.json`, `*_events.tsv` (`2316` video-aligned events), electrode/coordinate sidecars, merged `participants.tsv` / `participants.json`, and 4-file regular-Git `derivatives/neuralreport/` QC summary. All 256-byte BDF headers were anonymized (`X X X X`, `Startdate X X X X`, `01.01.85`).
- **Omitted**: Non-EEG modalities and precomputed derivatives (upstream derivatives/ (20991 files), eyetrack/ (8042 files), beh/ peripheral physiology tables (5768 files), and phenotype/ questionnaires (39 files)) plus outer `experiment1.zip`..`experiment5.zip` archive containers, which remain available at `10.5281/zenodo.24024314` (https://zenodo.org/records/24024314).

## Ethics Approval
- Verbatim from companion publication: "The City University of New York (CUNY) University Integrated Institutional Review Board"
- Verbatim from companion publication: "The experimental protocol was approved by the Institutional Review Boards of the City University of New York."
