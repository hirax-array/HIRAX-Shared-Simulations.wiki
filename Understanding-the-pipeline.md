This page is aimed to give a detailed orientation to the HIRAX simulation codes in this repository.

# DRIFT-SCAN

The code works principally in two main steps:
## 1. Make products
This step is performed by the file _`HIRAX_shared_simulations/conda_environment/src/driftscan-master/scripts/`_**`drift-makeproducts`**.

Inside this script, there is a function called `run_config` which calls an instance of the class `ProductManager` in 
_`HIRAX_shared_simulations/conda_environment/src/driftscan-master/drift/core/`_**`manager.py`**. The **`manager.py`** is the file that handles all the aspects of this products-making step. 

### Class `ProductManager` in **`manager.py`**
According to my understanding of this file, the class-method `from_config` of `ProductManager` looks after the proper directory handling concerned with the file specifying the configurations of the survey. The function `load_config` handles the loading of all the necessary (and stated) configurations of the survey. An example of a configuration file can be seen at _`HIRAX_shared_simulations/test_configs/`_**`prod_params.yaml`**. And finally, the function `generate`, as the name suggests, generates (gives) the products, namely, the beam-transfer matrices, Singular-value-decomposed spectrum of the visibilities, m-modes obtained by KL-transformation (Karhunen-Loeve transformation) of the visibilities, and the estimated power spectra. The _m-mode formalism_ is described in [arXiv:1401.2095](https://arxiv.org/abs/1401.2095).

## 2. Run pipeline
This step is performed by the file _`HIRAX_shared_simulations/conda_environment/src/driftscan-master/scripts/`_**`drift-runpipeline`**.

If you look at the `run_config` function in this script, there are two instances named `simulate` and `generate` of the class `PipelineManager` in the _`HIRAX_shared_simulations/conda_environment/src/driftscan-master/drift/pipeline/`_**`pipeline.py`**. 

### Class `PipelineManager` in **`pipeline.py`**
The function `simulate` in this class simulates the timestreams using the products made in the first step. The generate function, simultaneously gives m-modes, KL-modes, power spectra, and KL and PS maps (if requested for in the simulation configuration file). An example of this kind of configuration file can be seen at _`HIRAX_shared_simulations/test_configs/`_**`pipe_params.yaml`**.