## TPL installation via vcpkg

* Refs
  * https://github.com/Microsoft/vcpkg
  * https://docs.microsoft.com/en-us/cpp/build/vcpkg?view=vs-2019

### Install vcpkg

* Clone the vcpkg repository and create a working install
```
cd /d c:\work
# git clone https://github.com/microsoft/vcpkg.git
git clone https://github.com/kinetictheory/vcpkg.git
cd vcpkg
git checkout random123-new-port
bootstrap-vcpkg.bat
```

* Install TPLs needed by Draco
```
cd /d c:\work\vcpkg
vcpkg --triplet x64-windows install metis # might need to edit metis.h to avoid redefinition of CPP macros.
vcpkg --triplet x64-windows install gsl openblas msmpi parmetis random123 eospac
```

* Optionally, you can also try installing `boost[mpi]`, `cuda`, `hdf5`, `hypre`, `intel-mkl`, and `qt5`.

### Other required TPLs.

* Numdiff is more difficult to provide.  See instructions [here](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Install-TPLs-needed-by-Draco#numdiff)
