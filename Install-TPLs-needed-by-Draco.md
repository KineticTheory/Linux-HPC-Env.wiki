# Providing Third Party Libraries

* Draco uses many TPLs.  A couple are required and several are optional.  The text below details building and installing these TPLs.
* Prefer: [[TPL installs via vcpkg]]

## Required TPLs (use vcpkg)

* random123, gsl, openblas, metis
* `vcpkg install --triplet=x64-windows <name> `

## Required TPLS (manual install)

### Numdiff

* We use the already installed _MSYS2 MinGW 32-bit_ terminal to build _numdiff_, so open this terminal from the Start Menu. (Note: at least for me, _numdiff_ fails to compile under a _MSYS2 MinGW 64-bit_ session).
* Download the _numdiff_ sources: `wget https://bigsearcher.com/mirrors/nongnu/numdiff/numdiff-5.9.0.tar.gz`
* Expand the sources into a directory: `tar -zxvf numdiff-5.9.0.tar.gz`
* Create a build directory: `mkdir build && cd $_`
* Configure the project: `../numdiff-5.9.0/configure --prefix=/c/work/vendors64 --disable-nls --disable-gmp`
* Build and install: `make -j 8 install`
* Check that the files are in the right location and work from a Windows command prompt:
  * Start a windows command prompt: `cmd`
  * `cd /d c:\work\vendors64\bin`
  * `numdiff --version`

## Optional TPLs

### ParMetis

* Clone from https://github.com/KineticTheory/parmetis
* Start a _ x64 Native Tools Command Prompt for VS 2017_ from the _Start Menu_
* Create a build directory: 
  * `cd /d c:\work\vs2017`
  * `mkdir parmetis`
  * `cd parmetis`
* Configure the build directory
```
cmake -G "Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX=c:\work\vendors64\parmetis-4.3.0 \
   <path_to>/parmetis
```
* Compile and install
  * `cmake --build . --config Release --target install -j 8`

## Links

* Previous - [[Setup development directories]]
* Next - [[Notes on mixing VS and MinGW]]
* [Up - Wiki](https://github.com/KineticTheory/Linux-HPC-Env/wiki)
