---
title: feat(programs): add 15 open innovation programs
date: 2026-08-11
branch: feat/add-new-programs
request-source: "workspace-collection, 2026-08-11"
---

## Request

Add newly curated and verified open innovation programs and challenge bundles across global accelerators, corporate open innovation calls, and industry competitions.

## Changes

- Added 15 bilingual (EN/KO) program bundles under `content/programs/`:
  - `28digital-co-creation-accelerator` (28DIGITAL Co-Creation Accelerator)
  - `28digital-open-innovation-factory` (28DIGITAL Open Innovation Factory)
  - `diagnostics-firm-pfas-challenge` (Seeking Solutions to Overcome Limitations of Current PFAS Detection Methodologies)
  - `fashion-for-good-innovation` (Fashion for Good Innovation Programme)
  - `healthcare-innovation-world-cup` (17th Healthcare Innovation World Cup)
  - `iba-open-innovation-program` (iba Open Innovation Program)
  - `innovation-world-cup-iot-deeptech` (17th Innovation World Cup - IoT & DeepTech)
  - `medica-start-up-competition` (14th MEDICA Start-up COMPETITION)
  - `merck-research-grants-2026` (Merck Research Grants 2026)
  - `sainsburys-extending-hot-hold-life-of-food` (Extending the Hot Hold Shelf Life of Food and Maintaining Quality)
  - `sainsburys-on-farm-practice-verification-and-risk-identification-platform` (On-farm Practice Verification and Risk Identification Platform)
  - `sainsburys-understanding-on-farm-water-quality` (Understanding and Mitigating On-Farm Water Quality Risks)
  - `smart-building-construction-world-cup` (Smart Building / Construction World Cup)
  - `snowflake-startup-challenge` (Snowflake Startup Challenge 2026)
  - `st-innovation-challenge-edge-ai` (ST Innovation Challenge 2026: Edge AI)
- Added feature image assets and source attribution metadata for each program bundle.
- Normalized taxonomy entries (`industry` and `verticals`) to match PitchBook references.
- Verified mutual exclusivity between `status` and `deadline` fields in front matter.
- Filtered out ineligible programs (local entity establishment constraints) and expired/imminent deadlines to ensure actionable lead quality.

## Verification

- Ran `python3 scripts/check_programs.py`: 260 program files passed all frontmatter and taxonomy checks.
- Ran `hugo --gc --minify`: Production site build completed cleanly with 0 errors.
- Ran `gitleaks detect --no-git -v`: Verified zero secrets or PII leaks found.
