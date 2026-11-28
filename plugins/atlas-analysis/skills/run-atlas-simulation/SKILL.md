---
name: run-atlas-simulation
description: Select campaign-matched ATLAS Athena releases and run local detector simulation from existing EVNT to HITS, with optional digitization and reconstruction. Use for Run 3 release and AMI tag discovery, Geant4 smoke tests, LLP transport validation, or WSL and Data disk planning for simulation jobs.
---

# Run ATLAS detector simulation

Start with existing EVNT. The default deliverable is validated HITS. Continue to RDO, ESD or AOD when requested or when the requested validation needs them. Event generation, derivation and physics analysis have their own workflows.

## Establish the run contract

1. Identify the input files, event count, MC campaign or reference production, desired output tier, and full or fast simulation. Record whether the job needs pileup, trigger processing, or LLP/quasi-stable transport. Record input checksums and inspect the EVNT metadata for energy, event/weight information and generator provenance. For private EVNT, record any differences from the campaign reference.
2. Read [Campaign and release selection](references/releases.md). Derive the project, exact release and transform configuration for each requested stage from a representative central production. If the campaign is unclear, inspect the supplied dataset, analysis recommendations and project records. Keep the release choice provisional if those do not establish the target.
3. Read [Local execution](references/local-execution.md) for the Windows/WSL Data disk layout, resource checks, launch commands and recovery. Use the project's existing pinned wrapper or validated recipe when available. With bare transforms, set up each pinned release in its own clean shell and use its own work directory, logs and report. Verify the actual runtime and executable before launching.

## Prove the configuration at small scale

- Dry-run the existing workflow when supported and check that its plan starts from the intended EVNT. The first live test should normally use about 10 representative events, one local job, and a dedicated attempt directory. Test enough events to exercise input identity changes and requested LLP decay cases. Keep each job's random seed, event range and output paths explicit. Use the stage mapping and counts from the recipe when validating merged or seeded chunks.
- When developing a recipe, use the release-matched ART test or AMI transform configuration as the starting point. Expand campaign includes, flags and substep overrides in the actual release. Keep the requested physics settings explicit. For LLPs, verify particle definitions, truth strategy and transport through Geant4, including known detector/world boundary cases, against independent readback.
- Check every transform exit code and job report. Open each saved file with release-compatible software and check the event count and identities, plus relevant truth and weights. For reconstruction, check the requested output containers. Use actual readback to distinguish a transported decay from generator truth retained in the output.
- After a passing pilot, estimate disk usage and memory from measured results before scheduling larger batches. Preserve the original EVNT, prior attempts and validated outputs. Resume with the same input, configuration, seed and event range for an incomplete batch. Check the plan so a retry only repeats invalid or missing dependencies.

Return the chosen campaign and exact stage pins, any deviations, input checksums, executed commands, log/report and output locations, saved event counts, and the independent validation results. A private signal-only test establishes the behavior of its recorded configuration. Report pileup, trigger, and other unexercised stages explicitly.
