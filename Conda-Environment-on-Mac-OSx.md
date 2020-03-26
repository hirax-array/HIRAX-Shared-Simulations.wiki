While following the steps given in the README.md file on Mac-OS (Catalina here), the following error is encountered:

> ResolvePackageNotFound: 
> <br /> – libgfortran-ng=7.3.0
> <br /> – libgcc-ng=9.1.0
> <br /> – libstdcxx-ng=9.1.0

**Question**: 
Is there an alternative or a way around this?
<br /> These packages are apparently available in _conda_ only for Linux ([https://anaconda.org/anaconda/libgcc-ng](https://anaconda.org/anaconda/libgcc-ng))

**Solution**:
1. Comment out the lines above in the _environment.yaml_ file
2. Add the following lines in _~/.zshrc_ (for OSX=10.15) or _~/.bash_profile_ depending on the MAC-OSX you are using: (XX=OSX version number, example: 10.15 for Catalina)
   > export MACOSX_DEPLOYMENT_TARGET=10.<span style="color:red">XX</span>
   > <br /> export CAPUT_NO_OPENMP=1
   > <br /> export CORA_NO_OPENMP=1
3. Proceed with the steps in README.md

***

***
Please post comments if you have any other problems around this topic.