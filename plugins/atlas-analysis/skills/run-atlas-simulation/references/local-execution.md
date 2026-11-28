# Local execution on Windows and WSL

## Prepare the host

On the CalRatio workstation, the WSL distro is `atlas_al9`. Check it from PowerShell with `wsl.exe -d atlas_al9 -- whoami`. If the execution tool reports `Wsl/E_ACCESSDENIED`, use its supported permission request for the authorized WSL operation. On another host, identify the equivalent Linux environment and storage mounts before using these instructions.

| Purpose | CalRatio workstation location |
| --- | --- |
| Runtime/project, retained ROOT data, build products, attempts, logs and reports | Data disk `D:\calratio-testing\2511.02918`, mounted at `/mnt/d/calratio-testing/2511.02918` |
| Athena temporary scratch | Linux ext4 at `~/atlas/2511.02918/tmp/run3-spare-disk`, with separate attempt directories |
| Compact notes and summaries | The user's project workspace, when requested |

Confirm the Data disk is mounted at the expected path and has space for inputs, outputs and preserved attempts. In WSL, inspect the filesystems with `findmnt -T` and disk space with `df -h` on the runtime and scratch paths. Avoid running transforms from a OneDrive checkout. The tested split places durable files on the Data disk and Athena temporary files on ext4 because Fortran scratch rewrites failed on DrvFS. For bare transforms, use an ext4 attempt work directory and set `TMPDIR`, `TMP`, and `TEMP` to its ext4 scratch. Stage retained outputs to the Data disk after validation and retain diagnostic logs on failure.

Check `free -h`, `nproc` and existing Athena/transform jobs in WSL. In Windows, check available physical memory, system commit headroom (commit limit minus committed bytes) and free space on the Data disk. WSL free memory alone cannot establish Windows commit headroom. PowerShell can read both with these commands.

```powershell
$memoryStatus = Get-CimInstance Win32_PerfFormattedData_PerfOS_Memory
$memoryStatus.AvailableMBytes
($memoryStatus.CommitLimit - $memoryStatus.CommittedBytes) / 1GB
Get-PSDrive -Name D | Select-Object Used, Free
```

Start a new recipe with a single job and one transform thread if that mode is supported. Size batches and concurrency using measured peak memory, wall time and file sizes. Snakemake memory resources control scheduling. The five-point CalRatio run recovered under serial execution and a 12 GiB Windows commit launch reserve after write-allocation failures. Treat this as a tested guard for that workload and confirm available headroom before extending it.

## Launch a stage or use the existing wrapper

For bare transforms, start each stage in a clean Bash shell. This example checks the executable for the mc23g simulation pin. Substitute the matching project, version and transform for the next stage.

```bash
export ATLAS_LOCAL_ROOT_BASE=/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase
source "$ATLAS_LOCAL_ROOT_BASE/user/atlasLocalSetup.sh" --quiet
asetup AthSimulation,24.0.118
printf '%s %s %s\n' "$AtlasProject" "$AtlasVersion" "$BINARY_TAG"
command -v Sim_tf.py
Sim_tf.py --help
```

Source ATLAS setup with Bash strict mode disabled and check setup status and runtime identity before executing a transform. Apply the verified stage recipe to the explicitly selected inputs, event range, seed and output. For example, the simulation command has this shape once the recipe-specific options are populated in the Bash array `sim_recipe_args`.

```bash
Sim_tf.py --inputEVNTFile "$input_evnt" --outputHITSFile HITS.root \
  --maxEvents "$events" --skipEvents "$first_event" --randomSeed "$seed" \
  "${sim_recipe_args[@]}" > transform.log 2>&1
```
Record the full command, runtime, input hashes and job report. If using Snakemake, launch it from a clean shell and let its per-stage wrappers set up Athena.

The CalRatio runtime has a smoke configuration that selects ten events from a checksum-verified, transport-filtered `hcal750` EVNT. From a fresh `atlas_al9` shell, preview the HITS target.

```bash
cd /mnt/d/calratio-testing/2511.02918
bash run-workflow.sh detector-results/hcal750/d7aaa1fa8000/chunk0000/HITS.root \
  --dry-run --cores 1 --resources mem_mb=12000 \
  --rerun-incomplete --configfile workflow/run3-smoke.yaml \
  --config detector_events=10 detector_samples=hcal750 detector_chunk_size=10
```

Remove `--dry-run` to execute the planned work when requested. This exact configuration already has validated HITS on the Data disk, so the preview can show that there is nothing to do. The output path depends on the configuration. For a different configuration, preview `detector` to discover the corresponding chunk path, then target that HITS path or the requested RDO, ESD or AOD output directly. The aggregate `detector` target also requests downstream extraction and PHYSLITE. The local `run-detector.sh` entry point provides managed generation for its configured CalRatio benchmarks. For other DSIDs, resolve and generate or stage EVNT using [Generate or stage EVNT](evnt-input.md). Use the existing-EVNT source mode for compatible CalRatio samples, with the exact path, checksum, event count and applicable transport settings. For unrelated inputs, use a compatible project recipe or the pinned transforms directly. The CalRatio adapter is specific to its dark-pion event record.

## Recover and verify

Use separate attempt directories per chunk. A write-allocation error, truncated output or OOM calls for checking both Windows and Linux resource records and the scratch/data filesystems. Preserve the failed report and output for diagnosis. Resume serially after capacity is restored, retain successful chunks and recheck their counts and hashes. Before expanding the event count, verify the new event ranges and seeds and confirm which outputs the workflow will reuse.

The documented November 11 CalRatio pilot used existing EVNT and produced 10 entries each in HITS, RDO, ESD and AOD. Its local `workflow/run3-migration-validation.json` records the commands and evidence; `workflow/DETECTOR.md` describes the model-specific transport policy. Read model documentation before reusing its adapters for another sample.
