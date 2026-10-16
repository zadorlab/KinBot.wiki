# KinBot file structure

The `kinbot/` package, grouped by role:

* **Drivers**: `kb.py` (one well), `pes.py` (full PES, threads several `kb` runs), `thread_kinbot.py`.
* **Species and stereochemistry**: `stationary_pt.py` (the stationary-point class: geometry, bonds, chemid, resonance structures), `cheminfo.py` (RDKit/OpenBabel interface, SMILES embedding), `stereo_identity.py`, `species_routing.py` and `stereo_routing.py` (stereochemical identities, configured names, reuse checks), `axial_stereo.py` (cumulene handedness), `molecular_symmetry.py` and `symmetry.py` (atom mappings, external and internal symmetry numbers).
* **Reaction search**: `reaction_finder.py` and `reaction_finder_bimol.py` (candidate reactions by family), `reactions/` (one `reac_<family>.py` per reaction family with its constraint recipe), `reac_family.py` and `reac_General.py` (the step-wise constrained TS search), `reaction_generator.py` (runs each candidate: TS search, IRC, products), `irc.py`, `reaction_path.py` and `stereochemistry.py` (stereochemical pathway bookkeeping), `find_motif.py`, `modify_geom.py`, `zmatrix.py`, `geometry.py`.
* **Calculations**: `qc.py` (job writing, submission and result reading through ASE), `profiled_qc.py` and `theory.py` (per-level theory profiles), `fairchem_utils.py`, `ase_modules/` (KinBot's own ASE calculators), `tpl/` (job and MESS templates), `conformers.py`, `hindered_rotors.py`, `optimize.py` (conformers → L2 → rotors for one stationary point), `frequencies.py` (projected frequencies), `calculation.py` and `conformer_records.py` (result records), `molpro.py` and `orca.py` (L3 inputs), `reader_*.py`.
* **Statistical models**: `mess.py`, `mess_execution.py`, `mess_networks.py`, `mess_mirrors.py`, `mess_racemates.py`, `optical.py`, `optical_harmonic.py`, `conformer_counting.py`, `counting_contract.py`, `thermochemistry.py`, `product_complex.py`, `uncertaintyAnalysis.py`.
* **VRC-TST**: `vrc_tst_scan.py`, `vrc_tst_surfaces.py`, `fragments.py`, `pp_settings.py`, `pp_tables.py`.
* **Bookkeeping**: `parameters.py` (all input options and their defaults), `run_format.py` (calculation-format record), `rdkit_config.py`, `config_log.py`, `utils.py`, `constants.py`, `exceptions.py`, `postprocess.py` (summary files and PESViewer input).

Other directories:
* `tests/` the test suite (`pytest tests`).
* `examples/` input files for: `gvl_reactions` (reactions of gamma-valerolactone), `pentyl_pes` (full PES of the n-pentyl radical), `propanol_homolytic_scissions`, `propanol_radical_ME` (one well with conformers, L2 and rotors, followed by MESS), `stereochemical_h_transfer` (diastereotopic H transfers compared with an achiral control).
* `LICENSE`, `README.md`, `RELEASE_NOTES.md`, `pyproject.toml`.
