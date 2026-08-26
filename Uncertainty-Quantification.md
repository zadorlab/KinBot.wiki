[Back to Input](https://github.com/zadorlab/KinBot/wiki/Input-and-Keywords)

| parameter  | default  | description  | use with... |
|---|---|---|---|
|`uq` |0 | Turns the Uncertainty Analysis feature off (0)/ on (1). |MESS |
|`uq_n` |100 |Number of MESS input files generated/number of iterations of MESS calculations |MESS |
|`uq_max_runs`|5|Maximum number of MESS calculations submitted to the queue at once|MESS| 
|`well_uq`|0.5|Uncertainty in stable intermediate  energy, +/- 0.5 kcal/mol|MESS|
|`barrier_uq`|1.0|Uncertainty in saddle point (TS) energy, +/- 1.0 kcal/mol|MESS| 
|`freq_uq`|1.2|Uncertainty in harmonic positive frequencies, factor of 1.2 corresponds to values ranging from 0.833 to 1.2 times the original frequency. The factor is drawn log-uniformly and applied as `v' = v * freq_uq**(freq_uq_ref / v)`, so that a factor and its reciprocal, which are equally likely, cancel exactly. Scaling is exact at `freq_uq_ref`, and is larger for smaller and smaller for larger frequencies. Same quantity is used for the hindered rotor uncertainties.|MESS|
|`imagfreq_uq`|1.1|Uncertainty in imaginary frequency, factor of 1.1 corresponds to values ranging from 0.909 to 1.1 times the original frequency. Applied directly, without the frequency-dependent scaling of `freq_uq`.|MESS|
|`freq_uq_ref`|100.|Reference frequency in 1/cm at which `freq_uq` is applied as is. Below it the perturbation is amplified, above it dampened.|MESS|
|`freq_uq_max_exp`|4.|Cap on the amplification exponent `freq_uq_ref / v`, which bounds how strongly the very lowest frequencies are perturbed. The default of 4 freezes the amplification below `freq_uq_ref` / 4 = 25 1/cm. Raise it to recover the uncapped power law.|MESS|
|`epsilon_uq`|1.2|Multiplicative uncertainty factor of the epsilon Lennard-Jones parameter.|MESS|
|`sigma_uq`|1.2|Multiplicative uncertainty factor of the sigma Lennard-Jones parameter.|MESS|
|`enrelfact_uq`|1.2|Multiplicative uncertainty factor of the energy relaxation preexponential factor.|MESS|
|`enrelpow_uq`|1.2|Multiplicative uncertainty factor of the energy relaxation power.|MESS|
|`pstsymm_uq`|2.0|Multiplicative uncertainty factor of the phase space theory symmetry number.|MESS|
|`barrierless_rxn`|0|Whether or not you want to include barrierless channels in your MESS input file|MESS|
|`barrierless_template`|''|Name of the barrierless template file, which holds the barrierless block needed for MESS. See the `barrierless_mess.tpl` file in the `tpl` directory.|MESS|
|`barrierless_prod_template`|''|Name of the barrierless product template file, which holds the barrierless product block needed for MESS. See the `barrierless_prod_mess.tpl` file in the `tpl` directory.|MESS|
|`barrierless_energy`|0.|Energy of the barrierless step of the reaction.|MESS|
|`barrierless_states_file`|''|Name of the barrierless states file, which holds the state information for the barrierless step. See the `mc_flux.out` file in the `tpl` directory.|MESS|

While KinBot is fully restartable, some parameters cannot be changed upon restart without compromising the calculations. These are marked with an asterisk (*). 