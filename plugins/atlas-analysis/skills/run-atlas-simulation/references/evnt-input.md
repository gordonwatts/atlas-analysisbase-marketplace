# Generate or stage EVNT

## Resolve the starting input

- **Existing EVNT.** For a supplied file, record its source, checksum and metadata. To stage central EVNT, resolve the correct full scoped Rucio DID and file list. Trace the actual EVNT ancestor from the reference dataset in AMI, especially when the chain includes an EVNT merge or multiple productions for the same DSID. Use the analysis campaign and energy to choose among candidates. Preserve the DID and file IDs or checksums in the run record.
- **Fresh generation from an exact DSID.** Resolve the EVNT production the user means, then record the AMI generation tag whose transform is `Gen_tf.py`. A later EVNT merge tag may have a different release. Read the exact generation project and patched release, energy, job options, production arguments and required input datasets from AMI or production logs. Use the existing `find-atlas-datasets` skill for DSID discovery and the executable job-option include chain when needed.
- **Nearby DSID or supplied job options.** Find a reference with a matching hard process, decay, generator and input mode. Compare masses, lifetimes, UFO or cards, tune/PDF, matching and filters against the requested physics. Copy or import the executable job options and required fragments into a versioned private recipe. Record the parent DSID, exact source revision and deliberate changes, including dependent parameters such as widths or filter thresholds. Use a private job-option directory and identify the output as a private variant. For a new model, complete the model and job-option implementation before starting the detector chain.

Inspect the [PMG MCJobOptions repository](https://gitlab.cern.ch/atlas-physics/pmg/mcjoboptions) and the options actually available to the selected release on CVMFS. Resolve the DSID directory, top-level `mc.*.py`, executable includes, input checks and required external files. Prefer a release-matched snapshot or versioned source when reproducing a central recipe. Record what was actually run. A DSID and a current checkout alone can leave production inputs or the historical recipe unresolved.

## Run generation in the pinned environment

Set up the generation project in a clean shell using the procedure in [Local execution](local-execution.md). Verify `Gen_tf.py --help` and the selected release's job-option interface. Match legacy job options to their supported runtime/container and ComponentAccumulator job options to the appropriate CA release. For example, the audited mc23g ttbar reference uses legacy `AthGeneration,23.6.3` for `e8514`, with a separate `AthGeneration,23.6.37` EVNT merge. Use these pins only for that audited recipe. If the generation environment requires a different platform from the detector releases, set up and verify the supported container separately. Record any port to a different generation release as a private deviation and validate it independently.

Choose the recipe's exact input mode. Some job options generate hard events internally. Others require an upstream LHE/events tarball, gridpack or input configuration. Resolve the required version, order and checksums, and use the input arguments or lookup mechanism expected by those job options and the pinned transform. For example, use `--inputGeneratorFile` for a recipe that expects an external events file. Preserve the requested hard-event input provenance when using supplied LHE.

Run a small initial job with a known seed and enough accepted events for EVNT and detector readback. Follow the recipe's supported minimum event count and any generator-filter requirements. On the CalRatio workstation, use a dedicated ext4 generation work directory and place its `TMPDIR`, `TMP` and `TEMP` on ext4. Keep the retained EVNT, logs, cards, input manifest and selected diagnostics on the Data disk. An illustrative command shape for a verified local job-option directory is:

```bash
Gen_tf.py --jobConfig "$job_config" --ecmEnergy "$ecm_energy_mev" \
  --maxEvents "$events" --randomSeed "$seed" --outputEVNTFile EVNT.root \
  "${generator_recipe_args[@]}" > transform.log 2>&1
```

Populate `job_config` with the verified DSID or job-option directory in the form supported by the pinned transform. Set `generator_recipe_args` as a Bash array containing the recipe-specific CA or legacy arguments and required generator inputs, or initialize it empty when no extra arguments are needed. The ATLAS [MC generation tutorial](https://atlas-software.docs.cern.ch/analysis/analysis_tutorial/AnalysisSWTutorial/mc_generation/) shows a local job-option directory and a complete example. Keep each independent generation job's seed and work directory distinct.

## Hand off validated EVNT

Check the transform exit code, `jobReport.json`, generation log and `TestHepMC` or the release's equivalent truth checks. Independently open EVNT and check its saved event count, energy, generator configuration and weights. Record cross section and filter efficiency where available. For a private variant, check the changed physics settings against the generated truth, including LLP identities, lifetime and decay behavior where relevant. Save the exact command, release, seed, input and output hashes and job-option provenance.

Pass the validated EVNT path and checksum explicitly to the first detector stage, using the requested campaign's detector recipe. Confirm the detector dry run consumes that EVNT and schedules the intended stages. A DSID derived from generator metadata does not establish the detector configuration or LLP transport requirements.
