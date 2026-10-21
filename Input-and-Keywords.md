# Input file and keyword index

The main input is a json file (e.g. `input.json`) in the directory where the calculations are run. It lists the
options of the KinBot run; options with a default are optional. All keywords are case-sensitive. The json
file can be validated, e.g., with https://jsonlint.com/.

This is an example input:
```
{
"title":"pentyl_pes",
"queuing" : "slurm",
"queue_name" : "normal",
"charge" : 0,
"mult" : 2,
"method" : "b3lyp",
"basis" : "6-31+g*",
"qc" : "gauss",
"conformer_search" : 0,
"reaction_search" : 1,
"rotor_scan" : 0,
"high_level" : 0,
"pes" : 1,
"barrier_threshold" : 50.0,
"ppn" : 4,
"username" : "user",
"single_point_command" : "molpro -d /scratch/ --mpp -n 4",
"single_point_ppn" : 4,
"smiles" : "[CH2]CCCC"
}
```

Parameters marked with an asterisk (*) on the keyword pages must not change when a run is restarted. See
[Restarting](Restarting-KinBot-or-pes) for what may change between runs.

## Keyword pages

| page | covers |
|---|---|
| [General](General) | title, log verbosity, start-up cleanup |
| [Reactant](Reactant) | SMILES or structure, charge, multiplicity, clusters |
| [Stereochemistry](Stereochemistry) | fixed stereoisomers or racemic populations |
| [Reaction search](Reaction-Search) | what to run, reaction families, thresholds, product complexes (vdW wells), combinatorial search |
| [Reaction types](Reaction-Types) | description of each reaction family |
| [Conformers and rotors](Conformers-and-Rotors) | conformer searches (L0 and L1), hindered rotors, multi-conformer TST |
| [Quantum chemistry](Quantum-Chemistry) | codes, methods and basis sets for L1, L2 and L3, optimizers, theory profiles |
| [Computational environment](Computational-Environment) | queuing system, templates, cores, local mode |
| [Master equation](Master-Equation-Calculations) | MESS input and run, collision parameters |
| [Uncertainty quantification](Uncertainty-Quantification) | perturbed MESS inputs |
| [VRC-TST](VRC-TST) | scans and rotdPy input for barrierless reactions |

## Keyword index

**A**  
`allow_l2_without_conf` — [Conformers and rotors](Conformers-and-Rotors)  

**B**  
`barrier_threshold` — [Reaction search](Reaction-Search)  
`barrier_threshold_add` — [Reaction search](Reaction-Search)  
`barrier_threshold_L2` — [Reaction search](Reaction-Search)  
`barrier_uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`basis` — [Quantum chemistry](Quantum-Chemistry)  
`bimol` — [Reactant](Reactant)  
`bimol_families` — [Reaction search](Reaction-Search)  
`break_bonds` — [Reaction search](Reaction-Search)  
`break_valence` — [Reaction search](Reaction-Search)  

**C**  
`calc_aie` — [Reaction search](Reaction-Search)  
`calc_kwargs` — [Quantum chemistry](Quantum-Chemistry)  
`calcall_ts` — [Quantum chemistry](Quantum-Chemistry)  
`CalculationMethod` — [Master equation](Master-Equation-Calculations)  
`charge` — [Reactant](Reactant)  
`ChemicalEigenvalueMax` — [Master equation](Master-Equation-Calculations)  
`cluster` — [Reactant](Reactant)  
`collider` — [Master equation](Master-Equation-Calculations)  
`comb_lone` — [Reaction search](Reaction-Search)  
`comb_molec` — [Reaction search](Reaction-Search)  
`comb_pi` — [Reaction search](Reaction-Search)  
`comb_rad` — [Reaction search](Reaction-Search)  
`conf_grid` — [Conformers and rotors](Conformers-and-Rotors)  
`conformer_search` — [Conformers and rotors](Conformers-and-Rotors)  
`correct_submerged` — [Master equation](Master-Equation-Calculations)  

**D**  
`delete_intermediate_files` — [Computational environment](Computational-Environment)  
`difference_threshold` — [Conformers and rotors](Conformers-and-Rotors)  
`do_clean` — [General](General)  

**E**  
`EnergyRelaxationExponentCutoff` — [Master equation](Master-Equation-Calculations)  
`EnergyRelaxationFactor` — [Master equation](Master-Equation-Calculations)  
`EnergyRelaxationPower` — [Master equation](Master-Equation-Calculations)  
`EnergyStepOverTemperature` — [Master equation](Master-Equation-Calculations)  
`enrelfact_uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`enrelpow_uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`epsilon` — [Master equation](Master-Equation-Calculations)  
`epsilon_unit` — [Master equation](Master-Equation-Calculations)  
`epsilon_uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`error_missing_local` — [Computational environment](Computational-Environment)  
`ExcessEnergyOverTemperature` — [Master equation](Master-Equation-Calculations)  

**F**  
`families` — [Reaction search](Reaction-Search)  
`family_restrict` — [Reaction search](Reaction-Search)  
`fc_compile` — [Quantum chemistry](Quantum-Chemistry)  
`fc_device` — [Quantum chemistry](Quantum-Chemistry)  
`fc_model_path` — [Quantum chemistry](Quantum-Chemistry)  
`fc_task_name` — [Quantum chemistry](Quantum-Chemistry)  
`flat_ring_dih_angle` — [Conformers and rotors](Conformers-and-Rotors)  
`form_bonds` — [Reaction search](Reaction-Search)  
`free_rotor_thrs` — [Conformers and rotors](Conformers-and-Rotors)  
`freq_uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`freq_uq_max_exp` — [Uncertainty quantification](Uncertainty-Quantification)  
`freq_uq_ref` — [Uncertainty quantification](Uncertainty-Quantification)  

**G**  
`guessmix` — [Quantum chemistry](Quantum-Chemistry)  

**H**  
`high_level` — [Reaction search](Reaction-Search)  
`high_level_basis` — [Quantum chemistry](Quantum-Chemistry)  
`high_level_method` — [Quantum chemistry](Quantum-Chemistry)  
`hir_maxcycle` — [Conformers and rotors](Conformers-and-Rotors)  
`hom_sci_threshold_add` — [Reaction search](Reaction-Search)  
`homolytic_bonds` — [Reaction search](Reaction-Search)  

**I**  
`imagfreq_threshold` — [Quantum chemistry](Quantum-Chemistry)  
`imagfreq_uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`integral` — [Quantum chemistry](Quantum-Chemistry)  
`irc_maxcycle` — [Quantum chemistry](Quantum-Chemistry)  
`irc_maxpoints` — [Quantum chemistry](Quantum-Chemistry)  
`irc_stepsize` — [Quantum chemistry](Quantum-Chemistry)  

**K**  
`keep_chemids` — [Reaction search](Reaction-Search)  

**L**  
`l0` — [Quantum chemistry](Quantum-Chemistry)  
`l0_basis` — [Quantum chemistry](Quantum-Chemistry)  
`l0_calc_kwargs` — [Quantum chemistry](Quantum-Chemistry)  
`l0_conformer_search` — [Conformers and rotors](Conformers-and-Rotors)  
`l0_conformer_threshold` — [Conformers and rotors](Conformers-and-Rotors)  
`l0_max_dihed` — [Conformers and rotors](Conformers-and-Rotors)  
`l0_method` — [Conformers and rotors](Conformers-and-Rotors)  
`l0_profile` — [Quantum chemistry](Quantum-Chemistry)  
`l0_qc` — [Quantum chemistry](Quantum-Chemistry)  
`l0_qc_command` — [Quantum chemistry](Quantum-Chemistry)  
`l0_random_conf` — [Conformers and rotors](Conformers-and-Rotors)  
`l1` — [Quantum chemistry](Quantum-Chemistry)  
`l1_profile` — [Quantum chemistry](Quantum-Chemistry)  
`l2` — [Quantum chemistry](Quantum-Chemistry)  
`l2_profile` — [Quantum chemistry](Quantum-Chemistry)  
`L3_calc` — [Quantum chemistry](Quantum-Chemistry)  

**M**  
`max_bond_break` — [Reaction search](Reaction-Search)  
`max_dihed` — [Conformers and rotors](Conformers-and-Rotors)  
`me` — [Master equation](Master-Equation-Calculations)  
`me_code` — [Master equation](Master-Equation-Calculations)  
`me_skip_vdW` — [Master equation](Master-Equation-Calculations)  
`mess_command` — [Master equation](Master-Equation-Calculations)  
`method` — [Quantum chemistry](Quantum-Chemistry)  
`min_bond_break` — [Reaction search](Reaction-Search)  
`ModelEnergyLimit` — [Master equation](Master-Equation-Calculations)  
`mult` — [Reactant](Reactant)  
`multi_conf_tst` — [Conformers and rotors](Conformers-and-Rotors)  
`multi_conf_tst_boltz` — [Conformers and rotors](Conformers-and-Rotors)  
`multi_conf_tst_temp` — [Conformers and rotors](Conformers-and-Rotors)  

**N**  
`nrotation` — [Conformers and rotors](Conformers-and-Rotors)  

**O**  
`one_reaction_comb` — [Reaction search](Reaction-Search)  
`one_reaction_fam` — [Reaction search](Reaction-Search)  
`opt` — [Quantum chemistry](Quantum-Chemistry)  
`optical_factor_assumptions` — [Stereochemistry](Stereochemistry)  
`optical_population` — [Stereochemistry](Stereochemistry)  
`orcablocks` — [Quantum chemistry](Quantum-Chemistry)  
`orcasimpleinput` — [Quantum chemistry](Quantum-Chemistry)  

**P**  
`pes` — [Reaction search](Reaction-Search)  
`plot_hir_profiles` — [Conformers and rotors](Conformers-and-Rotors)  
`pp_length` — [VRC-TST](VRC-TST)  
`pp_on_atom` — [VRC-TST](VRC-TST)  
`pp_on_COM` — [VRC-TST](VRC-TST)  
`pp_oriented` — [VRC-TST](VRC-TST)  
`ppn` — [Computational environment](Computational-Environment)  
`PressureList` — [Master equation](Master-Equation-Calculations)  
`print_conf` — [Conformers and rotors](Conformers-and-Rotors)  
`profiled_l1_reuse_only` — [Quantum chemistry](Quantum-Chemistry)  
`profiled_theory` — [Quantum chemistry](Quantum-Chemistry)  
`pstsymm_uq` — [Uncertainty quantification](Uncertainty-Quantification)  

**Q**  
`q_temp_am1` — [Computational environment](Computational-Environment)  
`q_temp_hi` — [Computational environment](Computational-Environment)  
`q_temp_l3` — [Computational environment](Computational-Environment)  
`q_temp_mp2` — [Computational environment](Computational-Environment)  
`qc` — [Quantum chemistry](Quantum-Chemistry)  
`qc_command` — [Quantum chemistry](Quantum-Chemistry)  
`queue_job_limit` — [Computational environment](Computational-Environment)  
`queue_name` — [Computational environment](Computational-Environment)  
`queue_template` — [Computational environment](Computational-Environment)  
`queuing` — [Computational environment](Computational-Environment)  

**R**  
`random_conf` — [Conformers and rotors](Conformers-and-Rotors)  
`reaction_search` — [Reaction search](Reaction-Search)  
`rigid_hir` — [Conformers and rotors](Conformers-and-Rotors)  
`rigid_reaction_cutoff` — [Reaction search](Reaction-Search)  
`ringrange` — [Reaction search](Reaction-Search)  
`rotation_restart` — [Conformers and rotors](Conformers-and-Rotors)  
`rotdpy_dist` — [VRC-TST](VRC-TST)  
`rotdPy_mem` — [VRC-TST](VRC-TST)  
`rotor_0_test` — [Conformers and rotors](Conformers-and-Rotors)  
`rotor_scan` — [Conformers and rotors](Conformers-and-Rotors)  
`run_me` — [Master equation](Master-Equation-Calculations)  

**S**  
`scan_basis` — [Quantum chemistry](Quantum-Chemistry)  
`scan_method` — [Quantum chemistry](Quantum-Chemistry)  
`scan_step` — [Reaction search](Reaction-Search)  
`scratch` — [Computational environment](Computational-Environment)  
`sella_fmax` — [Quantum chemistry](Quantum-Chemistry)  
`sella_kwargs` — [Quantum chemistry](Quantum-Chemistry)  
`sella_steps` — [Quantum chemistry](Quantum-Chemistry)  
`sigma` — [Master equation](Master-Equation-Calculations)  
`sigma_uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`simultaneous_kinbot` — [Reaction search](Reaction-Search)  
`single_point_command` — [Quantum chemistry](Quantum-Chemistry)  
`single_point_key` — [Quantum chemistry](Quantum-Chemistry)  
`single_point_ppn` — [Computational environment](Computational-Environment)  
`single_point_qc` — [Quantum chemistry](Quantum-Chemistry)  
`single_point_template` — [Quantum chemistry](Quantum-Chemistry)  
`skip_chemids` — [Reaction search](Reaction-Search)  
`skip_families` — [Reaction search](Reaction-Search)  
`skip_reactions` — [Reaction search](Reaction-Search)  
`slurm_feature` — [Computational environment](Computational-Environment)  
`smiles` — [Reactant](Reactant)  
`solute` — [Reactant](Reactant)  
`specific_reaction` — [Reaction search](Reaction-Search)  
`stereo_reference` — [Stereochemistry](Stereochemistry)  
`structure` — [Reactant](Reactant)  

**T**  
`TemperatureList` — [Master equation](Master-Equation-Calculations)  
`title` — [General](General)  

**U**  
`uq` — [Uncertainty quantification](Uncertainty-Quantification)  
`uq_max_runs` — [Uncertainty quantification](Uncertainty-Quantification)  
`uq_n` — [Uncertainty quantification](Uncertainty-Quantification)  
`use_sella` — [Quantum chemistry](Quantum-Chemistry)  
`username` — [Computational environment](Computational-Environment)  

**V**  
`vdW_detection` — [Reaction search](Reaction-Search)  
`verbose` — [General](General)  
`vrc_tst_high_basis` — [VRC-TST](VRC-TST)  
`vrc_tst_high_method` — [VRC-TST](VRC-TST)  
`vrc_tst_noscan` — [VRC-TST](VRC-TST)  
`vrc_tst_sample_basis` — [VRC-TST](VRC-TST)  
`vrc_tst_sample_method` — [VRC-TST](VRC-TST)  
`vrc_tst_scan` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_basis` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_deviation` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_method` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_molpro_key` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_molpro_tpl` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_points` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_reac_cent` — [VRC-TST](VRC-TST)  
`vrc_tst_scan_sella` — [VRC-TST](VRC-TST)  
`vts_ang_dev` — [VRC-TST](VRC-TST)  

**W**  
`well_uq` — [Uncertainty quantification](Uncertainty-Quantification)  

**Z**  
`zf` — [Computational environment](Computational-Environment)  

### Old names

`semi_emp_conformer_search`, `L0_conformer_search`, `semi_emp_method`, `max_dihed_semi_emp`,
`random_conf_semi_emp` and `semi_emp_confomer_threshold` are still accepted, with a warning, for the `l0_*`
keywords on [Conformers and rotors](Conformers-and-Rotors).

### Accepted but without effect

`hbond`, `rotation_restart_threshold`, `pp_orient` and `mesmer_command` are read from the input but are not
used by the current code. `theory_preset` must be left empty. `input_file` and `profiled_route_file` are set
by KinBot and should not be given.
