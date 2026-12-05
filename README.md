[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001108-blue)](https://doi.org/10.82901/nemar.nm001108)

# PsPM-DoxMem2: Pupil, SCR, ECG, EMG and respiration measurement in a classical pavlovian discriminant delay fear conditioning task, reminder under doxycycline/placebo, retention and re-learning

## Overview

Continuous 1000 Hz orbicularis oculi startle-eyeblink EMG, limb ECG (Lead II), palmar skin conductance response (SCR), thoracic respiration, and acoustic startle sound channel recordings from 79 healthy human participants across 3 sessions (237 recordings, 54.48 total hours) during a Pavlovian discriminant delay fear conditioning, Day 8 pharmacological reminder (200 mg doxycycline vs placebo), and Day 15 retention/re-learning study.

## Conversion and Quality Notes

Source MATLAB PsPM WDQ/Cogent files were converted to BIDS-EMG (`*.bdf` at 1000 Hz, anonymized headers). EMG and ECG channels were scaled by `1e-3` V to millivolt-range electrode voltage for BDF storage; SCR is in uS, respiration and sound channels in A/D Volts. Note `sub-32` `ses-02` and `sub-40` `ses-01` had 100% NaN in the source SCR channel (marked `status=bad` in `channels.tsv` and zero-filled in BDF), and `sub-28` `ses-01` had a 26,000-sample NaN dropout zero-filled and documented in `channels.tsv`.


## Citation and contact

Dominik R. Bach, Monika Näf, Markus Deutschmann, Shiva K. Tyagarajan, Boris B. Quednow. "PsPM-DoxMem2: Pupil, SCR, ECG, EMG and respiration measurement in a classical pavlovian discriminant delay fear conditioning task, reminder under doxycycline/placebo, retention and re-learning". https://zenodo.org/records/3460921. This deposit is a signal-identical BIDS conversion of that release.

## Source

- Bach DR, Naef M, Deutschmann M, Tyagarajan SK, Quednow BB (2019). Journal of Neuroscience 39(42):8408-8417. https://doi.org/10.1523/jneurosci.1285-19.2019
- Zenodo: https://zenodo.org/records/3460921 (DOI: https://doi.org/10.5281/zenodo.3460921)

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was conducted in accord with the Declaration of Helsinki and approved by the governmental research ethics committee (Kantonale Ethikkomission Zurich, KEK-ZH 2014-0669) and the Swiss Agency for Therapeutic Products (Swissmedic, 2015DR1136). All participants gave written informed consent using a form approved by the ethics committee.

## At a glance

- 79 participant(s); 3 session(s); task(s): acquisition, reminder, retentionrelearning (conversion is signal-identical; details in Conversion above).

## Exact source version

Converted from Zenodo record 3460921, version 1.0.1 (DOI 10.5281/zenodo.3460921, https://zenodo.org/records/3460921). The all-versions (concept) DOI 10.5281/zenodo.3441715 is listed here only as a pointer to the other releases; the data in this deposit come from version 1.0.1.
