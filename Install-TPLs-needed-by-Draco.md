# Providing Third Party Libraries

* Draco uses several TPLs.  A couple are required and several are optional.  The text below details building and installing these TPLs.
* Optional: alternate [[TPL installs via vcpkg]]
* I recommend the following directory layout:

```
c:\work\draco                        # source dir
       \jayenne                      # source dir
       \gsl                          # source dir
       \vendors32\bin                # 32-bit vendors
                 \gsl-2.4
                 \Random123-1.09
       \vendors64\bin                # 64-bit vendors
                 \gsl-2.4
                 \Random123-1.09
       \vs2017_x64\d                 # build directory for Visual Studio 2017 Win64 
                 \install
                 \j
       \vs2017_x64-scalar\d          # build directory for Visual Studio 2017 Win64 (no MPI)
                 \install
                 \j
```

## Required TPLs

### Random123

* This is a header only TPL.  
* Download location: http://www.deshawresearch.com/downloads/download_random123.cgi/
* These files should be expanded into a directory named `Random123-v.v` under `c:\work\vendors64`

### Gnu Scientific Library

* I am assuming that you are using the directory layout described above.
* Clone sources for GSL:
```
cd c:\work
git clone git@github.com:KineticTheory/gsl
```
* Build and install the libraries
```
cd vs2017_x64/gsl
cmake -G"Visual Studio 15 2017 Win64" -DGSL_INSTALL_MULTI_CONFIG=ON \
      -DBUILD_SHARED_LIBS=ON -DMSVC_RUNTIME_DYNAMIC=ON 
      -DCMAKE_INSTALL_PREFIX=c:\work\vendors64\gsl-2.4 c:\work\gsl
cmake --build . --target install --config Debug -- -m
cmake --build . --target install --config Release -- -m    
```
* Repeat for above build commands for 32-bit builds with the following changes:
  * Use `-DCMAKE_INSTALL_PREFIX=c:\work\vendors32\gsl-2.4`
  * Use `-G"Visual Studio 15 2017"`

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

### LAPACK and BLAS

* I have a lightweight project on GitHub that makes building LAPACK for Visual Studio compatibility much easier.
  * https://github.com/KineticTheory/lapack-visualstudio-mingw-gfortran
* Requirements:
  * [Visual Studio](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Download-and-install-basic-tools#visual-studio)
  * [MSYS2 MinGW 64-bit installed (with gcc, gfortran, and mingw-make)](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Download-and-install-basic-tools#msys2-shell).
  * [CMake installed](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Download-and-install-basic-tools#cmake)
* Clone the helper-project using git (git bash, tortoise-git, whatever)
  * `git clone git@github.com:KineticTheory/lapack-visualstudio-mingw-gfortran`
* Start a _ x64 Native Tools Command Prompt for VS 2017_ from the _Start Menu_
* Create a build directory: 
  * `cd /d c:\work\vs2017`
  * `mkdir netlib-lapack`
  * `cd netlib-lapack`
* Configure the build directory
```
cmake -G "Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX=c:\work\vendors64\lapack-3.8.0 \
   <path_to>/lapack-visualstudio-mingw-gfortran
```
* Compile and install
  * `cmake --build . --config Release --target install -j 8`
* In the install directory, copy `dll` files from the `bin` directory to the `lib` directory.

### Metis

* Clone from https://github.com/KineticTheory/metis
* Start a _ x64 Native Tools Command Prompt for VS 2017_ from the _Start Menu_
* Create a build directory: 
  * `cd /d c:\work\vs2017`
  * `mkdir metis`
  * `cd metis`
* Configure the build directory
```
cmake -G "Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX=c:\work\vendors64\metis-5.1.0 \
   <path_to>/metis
```
* Compile and install
  * `cmake --build . --config Release --target install -j 8`
* In the install directory, copy `dll` files from the `bin` directory to the `lib` directory.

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

## Vendor environment setup file:

* I usually create a batch file named `setupvendors.bat` for each vendor directory (32-bit and 64-bit).  
* This setup file should have contents similar to this example:

```batch
@echo off

rem https://stackoverflow.com/questions/8756804/check-a-string-for-a-substring-in-a-batch-file-windows

rem gfortran from msys2 + mingw64
if NOT EXIST C:\msys64\mingw64\bin ( goto nofortran )
set PATH=%PATH%;C:\msys64\mingw64\bin
set CAFS_Fortran_COMPILER=C:\msys64\mingw64\bin\gfortran.exe
:nofortran

if EXIST %PROGRAMFILES%\CMake\bin (
  set PATH=%PATH%;%PROGRAMFILES%\CMake\bin
)

set "PATH=%PATH%;c:\Program Files (x86)\Microsoft Visual Studio\Shared\Python36_64"
rem set PATH=%PATH%;"c:\Program Files\Microsoft MPI\Bin"

if EXIST c:\work\vendors64\ ( goto setvdir ) else ( goto vdirnf )
:setvdir

echo.
echo Setting environment variables...
echo.
set VENDOR_DIR=c:\work\vendors64
set RANDOM123_INC_DIR=%VENDOR_DIR%\Random123-1.08
set GSL_ROOT_DIR=%VENDOR_DIR%\gsl-2.4
set QTDIR=C:\Qt\Qt5.11.1\5.11.1\msvc2017_64
set CMAKE_PREFIX_PATH=%VENDOR_DIR%\lapack-3.8.0;%VENDOR_DIR%\metis-5.1.0;%VENDOR_DIR%\parmetis-4.0.3;%VENDOR_DIR%\superlu-dist-5.4.0;%VENDOR_DIR%\boost-1.68.0
rem set LAPACK_LIB_DIR=%VENDOR_DIR%\lapack-3.8.0\lib
rem set LAPACK_INC_DIR=%VENDOR_DIR%\lapack-3.8.0\include
echo   VENDOR_DIR        = %VENDOR_DIR%
echo   RANDOM123_INC_DIR = %RANDOM123_INC_DIR%
echo   GSL_ROOT_DIR      = %GSL_ROOT_DIR%
echo   CMAKE_PREFIX_PATH = %CMAKE_PREFIX_PATH%
echo   QTDIR             = %QTDIR%

rem numdiff and doxygen should be here...
set PATH=%PATH%;%VENDOR_DIR%\bin

if EXIST %PROGRAMFILES%\TortoiseGit\bin (
set SVN_SSH=%PROGRAMFILES%\TortoiseGit\bin\TortoisePlink.exe
)

echo. 
echo Locations of required tools...
echo. 
where /q cmake
if %ERRORLEVEL% == 0 (echo   cmake   : found) else ( goto nocmake )
where /q mpiexec
if %ERRORLEVEL% == 0 (echo   mpiexec : found) else ( goto nompi )
rem where /q python
rem if %ERRORLEVEL% == 0 (echo python: found) else ( goto nopython )
where /q numdiff
if %ERRORLEVEL% == 0 (echo   numdiff : found) else ( goto nonumdiff )
where /q gfortran
if %ERRORLEVEL% == 0 (echo   gfortran: found) 
where /q doxygen
if %ERRORLEVEL% == 0 (echo   doxygen : found) 
echo.


set CWD=%CD%
echo cmake -DCMAKE_INSTALL_PREFIX=%CWD%..\t -G "Visual Studio 15 2017 Win64" c:\work\draco
goto:eof

rem Error messages...

:vdirnf
echo FATAL ERROR :: VENDOR_DIR=c:\work\vendors64 was not found.
goto:eof

:nocmake
echo FATAL ERROR :: cmake was not found in PATH.
goto:eof

:nopython
echo FATAL ERROR :: python was not found in PATH.
goto:eof

:nonumidff
echo FATAL ERROR :: numdiff was not found in PATH.
goto:eof

:nompi
echo FATAL ERROR :: mpiexec was not found in PATH.
goto:eof
```


## Links

* Previous - [[Setup development directories]]
* Next - [[Notes on mixing VS and MinGW]]
* [Up - Wiki](https://github.com/KineticTheory/Linux-HPC-Env/wiki)
