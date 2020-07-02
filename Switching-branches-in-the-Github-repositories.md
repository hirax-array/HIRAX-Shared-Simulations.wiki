This page informs about the detailed process of switching to another branch in a particular git repository (eg. driftscan-master) so that one can use the pipeline for a particular purpose. 

1. Go to the repository location in the environment directory
   Eg.: `cd /path/to/HIRAX-Shared-Simulations/conda_environment/src/driftscan-master`
2. Fetch and view all the branches using
>  1. git branch -a
>  2. git fetch --all
>  3. git branch -a
3. Then for switching to the desired branch (eg.: from `master` to `upstream_merge`)
>  1. git checkout upstream_merge
4. If you are using the anaconda environment `HIRAX-Shared-Simulations`, run
>  `python setup.py develop`