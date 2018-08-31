# Custom Configuration for some development tools

## Microsoft MPI

* MS MPI works out of the box for Visual Studio projects.  However, Draco will use the CMakeAddFortranSubdirectory feature to generate Makefile+gfortran CMake external projects to support Fortran components.  These Fortran components must link against a compatible MPI library.  These instructions explain how to create a `libmpi.a` library from MS MPI's dll library that can be used in MinGW.
* Start a MinGW64 shell
  - Navigate tow a working directory: `cd /i/work/vendors`
  - Generate a `msmpi.def` file from `msmpi.dll`:  `gendef /c/windows/system32/msmpi.dll`
  - Use the dll and the def file to generate a static library: `dlltool -d msmpi.def -l libmsmpi.a -D msmpi.dll`
  - Install the new MinGW compatible MS MPI library to a standard location `cp libmsmpi.a /c/program files/microsoft mpi/bin/.`
  - Clean up temporary files: `rm msmpi.def`
* Patch MS MPI's Fortran Header.
  - Edit `C:\Program Files (x86)\Microsoft SDKs\MPI\Include\mpif.h`
  - Replace `INT_PTR_KIND()` with `8`.
