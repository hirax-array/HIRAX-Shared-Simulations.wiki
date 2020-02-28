``While following the steps given in the description file on Mac-OS (Catalina here), the following error is encountered:

ResolvePackageNotFound: 
  - libgfortran-ng=7.3.0
  - libgcc-ng=9.1.0
  - libstdcxx-ng=9.1.0

Question: 
1. Is there an alternative or a way around this?

These packages are apparently available in conda only for Linux (Example: [https://anaconda.org/anaconda/libgcc-ng](https://anaconda.org/anaconda/libgcc-ng))

Solution:
1. Comment out the lines above in the environment.yaml file
2. Add the following lines in _~/.zshrc_ (for OSX=10.15) or _~/.bash_profile_ depending on the MAC-OSX you are using:
   > export MACOSX_DEPLOYMENT_TARGET=10.XX (XX=OSX version number, example: 10.15 for Catalina)
   > <br /> export CAPUT_NO_OPENMP=1
   > <br /> export CORA_NO_OPENMP=1
