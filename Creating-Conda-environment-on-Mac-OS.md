While following the steps given in the description file on Mac-OS (Catalina here), the following error is encountered:

ResolvePackageNotFound: 
  - libgfortran-ng=7.3.0
  - libgcc-ng=9.1.0
  - libstdcxx-ng=9.1.0

Question: 
1. Is there an alternative or a way around this?

These packages are apparently available in conda only for Linux (Example: [https://anaconda.org/anaconda/libgcc-ng](https://anaconda.org/anaconda/libgcc-ng))

Solution:
1. Comment out the lines above in the environment.yaml file
2. Add the following in _~/.zshrc_ or _~/.bash_profile_ depending on the MAC-OSX you are using
\\ export MACOSX_DEPLOYMENT_TARGET=10.15
\\ export CAPUT_NO_OPENMP=1
\\ export CORA_NO_OPENMP=1
