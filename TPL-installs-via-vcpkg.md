## TPL installation via vcpkg

* Refs
  * https://github.com/Microsoft/vcpkg
  * https://docs.microsoft.com/en-us/cpp/build/vcpkg?view=vs-2019

### Install vcpkg

* Clone the vcpkg repository and create a working install
```
cd /d c:\work
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
bootstrap-vcpkg.bat
```

* Install TPLs needed by Draco
```
cd /d c:\work\vcpkg
vcpkg --triplet x64-windows install gsl
vcpkg --triplet x64-windows install metis # might need to edit metis.h to avoid redefinition of CPP macros.
vcpkg --triplet x64-windows install openblas
vcpkg --triplet x64-windows install msmpi
vcpkg --triplet x64-windows install parmetis
vcpkg --triplet x64-windows install random123
vcpkg --triplet x64-windows install eospac
```

* Optionally, you can also try installing `boost[mpi]`, `cuda`, `hdf5`, `hypre`, `intel-mkl`, and `qt5`.

### Other required TPLs.

* Random123 is a header only TPL.  Install instructions are [here](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Install-TPLs-needed-by-Draco#random123)
* Numdiff is more difficult to provide.  See instructions [here](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Install-TPLs-needed-by-Draco#numdiff)
