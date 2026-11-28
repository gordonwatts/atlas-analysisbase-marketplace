# Campaign and release selection

## Find the production recipe

1. Choose a complete central dataset name for the target campaign, energy and requested processing mode. Prefer the analysis group's recommended sample or a known nominal reference. For special paths such as quasi-stable LLPs, use a matching simulation tag or verify which model-specific settings must be carried into the nominal recipe.
2. Follow AMI dataset provenance across the relevant tiers. With the ATLAS Analysis Facility connector, use the AMI dataset provenance lookup and `ami_get_ami_tag` for each individual tag. Otherwise use [ATLAS AMI](https://ami.in2p3.fr/) or pyAMI (`AMIGetDatasetProv`, `AMIGetAMITagInfo`). Record the reference dataset, tags and lookup date. The transform and tag description identify the stage. A tag prefix alone can also occur on a merge. Confirm any test, superseded, invalid or specialized tag against the campaign recommendations.
3. Use the tag's project and exact `SWReleaseCache` patch version. Record the transform, geometry, conditions, simulator, beam-spot and run/lumi configuration, campaign includes, pre/post includes and executables, and substep-specific release overrides. Follow the input provenance for presampled pileup or overlay if the scope includes it. Confirm configuration syntax against the pinned release's `--help` and release-matched ART tests. The [ATLAS production workflow tutorial](https://atlas-software.docs.cern.ch/athena/developers/tutorial/production/) describes the transform and ART workflow.
4. Verify the selected project/release/platform on CVMFS. Explore `/cvmfs/atlas.cern.ch/repo/sw/software` or use `asetup` in a fresh shell. Check the active project, version and resolved transform path after setup. A recent installed release is suitable for a private test when it meets the requested contract. If a required pin is unavailable on the host, document the mismatch and use a supported environment or obtain a decision before changing a campaign-matching run.

## Map the requested stages

| Stage | Typical local transform | File handoff |
| --- | --- | --- |
| Event generation when requested | `Gen_tf.py` | Job options and any recipe-required generator inputs to EVNT |
| Simulation | `Sim_tf.py` | EVNT to HITS |
| Signal-only digitization | `Digi_tf.py` | HITS to RDO |
| Reconstruction from RDO | `Reco_tf.py` | RDO to ESD and/or AOD |
| Central overlay and reconstruction | Campaign-specific recipe, often `Reco_tf.py` | Signal HITS and presampled background RDO to reconstructed output |

Use the transform argument names and campaign settings from the chosen release. A central overlay recipe can run digitization, trigger and reconstruction substeps in one transform. Its presampling, merge and trigger settings belong to those stages.

## Worked example — mc23g

A November 2026 audit of the mc23g ttbar chain for DSID 601229 found the following configuration. These are reference pins for that production.

| Stage | AMI tag | Project and release | Configuration |
| --- | --- | --- | --- |
| Full quasi-stable simulation | `s4618` | `AthSimulation,24.0.118` | `FullG4MT_QS`, `Campaigns.MC23gSimulationMultipleIoV`, geometry `ATLAS-R3S-2021-03-02-00`, conditions `OFLCOND-MC23-SDR-RUN3-11-01` |
| Presampled-background digitization | `d2117` | `Athena,24.0.129` | Background RDO production |
| Central overlay and reconstruction | `r17610` | `Athena,24.0.129` | `Campaigns.MC23g`, conditions `OFLCOND-MC23-SDR-RUN3-11-02`, trigger substep `RDOtoRDOTrigger:Athena,24.0.117.2` |

The local SVEJ pilot used the simulation pin and the reconstruction pin, with separate signal-only digitization and reconstruction. It kept private LLP definitions and truth configuration, 13 TeV EVNT, zero pileup and disabled trigger processing. See [Local execution](local-execution.md) for the tested entry point and host settings.
