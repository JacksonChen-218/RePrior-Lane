# RePrior-Lane

Official repository for **Beyond Static Confidence: Reliability-Decoupled State-Conditioned Ordering for Lane Detection**, accepted to the **AAAI 2027 Main Track**.

## Overview

RePrior-Lane improves how anchor-based lane detectors rank candidate lanes. RSR estimates geometric reliability separately from lane existence confidence. SCOR updates the order of the remaining candidates as lanes are selected during non-maximum suppression (NMS).

## Code Release

We are preparing the code for public release alongside our other commitments and plan to make it available in this repository within three months.

### TODO

- [ ] Add the paper link and BibTeX citation when available.
- [ ] Release the RSR and SCOR implementations.
- [ ] Release training and evaluation scripts and configurations.
- [ ] Document how to generate SCOR training targets from offline rollouts.
- [ ] Add instructions for installation, dataset preparation, and reproducing the CULane results.

## Contributors

- **[OpenAI Codex](https://github.com/codex)** helped draft the README, repository description, and release checklist.
