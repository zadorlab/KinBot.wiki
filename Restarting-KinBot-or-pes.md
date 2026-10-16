# Restarting KinBot or pes

KinBot and pes can be restarted in the same directory and continue where they left off: finished jobs are
read from `kinbot.db` and the output files, running jobs are waited for, and only missing jobs are submitted.
A few rules make this safe.

## What a directory remembers
* `.kinbot_run.json` records the calculation format and the RDKit version and settings. A restart requires
  the same format and RDKit version; KinBot checks this before touching any file. Directories from an older
  KinBot version (or without the record) cannot be resumed: start them in a fresh directory, keeping the old
  results with their old version. Save the environment (e.g. a conda export) with each project.
* `.kinbot_theory_jobs.json` exists when theory profiles are used; it records the methods and the level of
  every job (see [Quantum Chemistry](https://github.com/zadorlab/KinBot/wiki/Quantum-Chemistry)).
* `conf/<name>_low.<ext>` marks a finished conformer search, which is then not repeated.
* A job's `done` stamp is only accepted once its result row is in `kinbot.db`; after a queued job leaves the
  queue KinBot waits up to 60 s for its complete result before reporting a failure.

## Parameters that can be changed on restart
* `barrier_threshold`, `barrier_threshold_L2`, `simultaneous_kinbot`, `skip_chemids`, `keep_chemids`, `skip_reactions`
* `high_level` — but not after hindered-rotor scans exist, since L1 and L2 scans share their file names
  (with pes, the barrier threshold refers to L2 once it is requested)
* `conformer_search` — only before L2, otherwise the lowest conformers are not propagated to L2 and L3
* `rotor_scan`, `me`, `run_me`, `me_skip_vdW` and the MESS settings
* `queue_template`, `qc_command`, profile `command` and `device`, `fc_compile`, `ppn`, `queue_job_limit`

## Parameters that must not change
Everything that defines the chemistry or the level of theory: `smiles`/`structure`, `charge`, `mult`,
`qc`, `method`, `basis`, `high_level_*`, the profiles' methods, models, optimizer and frequency mode,
`scan_method`/`scan_basis`, `conf_grid`, `nrotation`, `max_dihed`, `random_conf`, `optical_population`.
With profiles KinBot refuses such a change explicitly; without profiles it is not detected, so the results
would silently mix levels. Use a fresh directory instead.

## Atom numbering
Atom numbering is key. If pes is restarted from a well other than the initial one, define it by its `structure`,
not by SMILES: a SMILES does not preserve the atom order.

A typical scenario is to run pes first without L2, conformer search and rotor scans to learn the shape of the
PES and a good barrier threshold, then restart with those switched on.
