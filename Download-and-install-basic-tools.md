# Download and install Windows tools that support Draco development

## MSYS2 shell

* Linux shell and gfortran.  These tools are needed to build the Fortran portions of Draco. 
* Install [msys2](http://www.msys2.org/) and some GNU build tools.
  - After installing, run the msys2 shell  
  - Update the installation: `pacman -Syuu` (repeat as needed)
  - Update the package database: `pacman -Sy pacman`
  - Install mingw32: `pacman -S mingw-w64-i686-gcc`
  - Install mingw64: `pacman -S mingw-w64-x86_64-gcc`
  - Install make: `pacman -S mingw64/mingw-w64-x86_64-make`
  - Search for other packages: `pacman -Ss fortran` ==> mingw-w64-i686-gcc-fortran   
  - Install 32-bit and 64-bit gfortran: 
    - `pacman -S mingw-w64-i686-gcc-fortran`
    - `pacman -S mingw64/mingw-w64-x86_64-gcc-fortran`
   - To prepare MS MPI for use with msys/gfortran we will also need `gendef`
     - `pacman -S mingw-w64-i686-tools`
   - Optional
     - `pacman -S git`

## Visual Studio

* These instructions assume that you will use Visual Studio to provide the C and C++ compilers.
* Download and install [Visual Studio 2017 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)  

## Git

* Install [TortoiseGit](https://tortoisegit.org/)
* Install [Git for Windows](https://gitforwindows.org/)

## CMake

* CMake is required to configure the project.  CMake will generate the Visual Studio Solution files.
* Install [CMake 3.11+](https://cmake.org/download)

## MPI

* Download and install [Microsoft MPI](https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx)

## Python

* Download and install [Python 2.7 for Windows](https://www.python.org/downloads/windows/)
