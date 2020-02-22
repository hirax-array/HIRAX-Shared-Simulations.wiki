For the purpose of testing of different parameters, I (Viraj) have started DriftScan runs on Baobab on smaller scales. 

In particular, we have used the following specifications:
1. telescope > hirax_spec > freq_upper: 600
2. telescope > hirax_spec > num_freq: 32 (hirax_spec)
3. telescope > hirax_spec > hirax_layout > grid_size: 5
4. telescope > hirax_spec > hirax_beam > {type: gaussian, diameter: 6.0, fwhm_factor: 1.0}

Also, while doing this, we have split the _prod_params.yaml_ into two parts to separate the power spectrum estimation from the product making modules:
1. _prod_params.yaml_ with 
   config > {beamtransfers: Yes, kltransform: Yes, psfisher: No}
2. _ps_params.yaml_ with
   config > {beamtransfers: No,  kltransform: No,  psfisher: Yes}
