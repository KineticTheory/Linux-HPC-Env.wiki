For 2020, I will attempt to setup a Visual Studio 2019 developer environment for [Draco](https://github.com/lanl/Draco].  I will keep my notes here.

## Install VS2019

* Download and install the [Community Edition](https://visualstudio.microsoft.com/downloads/).

## Configure VS2019 to interact with github

* We can out choose an *out-of-tree build*, be setting a build root and an install location as described [below.](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Notes-on-VS-2019#workflow)
* [Work with forked github repositories and upstream repositories](https://doc.fireflymigration.com/working-with-github-fork-in-visual-studio.html).

## Install TPLs

* [[TPL installs via vcpkg]]
* Random123 is available as a vcpkg at [KT's fork of vcpkg](https://github.com/kinetictheory/vcpkg).
* Some tools should be installed via Windows
  * CMake
  * Doxygen (and Graphviz)
  * Numdiff
  * gfortran via MinGW-w64.

## Workflow

* Start VS 2019
* (Checkout code)
* "Open Folder" at git checkout location
  * CMake will start running automatically (but may fail unless settings below are already set).
* [Configure CMake settings](https://docs.microsoft.com/en-us/cpp/build/cmakesettings-reference?view=vs-2019#environment-variables)
  * Open "Solution Explorer" --> Home --> Right click on `CMakeLists.txt` --> CMake Settings
  * Set Configuration type = `Debug`
  * Toolset = `msvc_x64_x64`
  * Toolchain = "[[sample-vs2019-toolchain.cmake]]" (or similar)
  * Set Build root = `c:/work/vs2019-${name}/draco` (sources are at `c:\work\[github-moniker]\Draco`).
  * Set CMake variables as needed.
  * Set [MSBuild command arguments](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-command-line-reference?view=vs-2019) (e.g.: `msbuild -help` --> `-verbosity:minimal -m:8`)
  * CTest command args: `-j 8 --output-on-failures`
  * Select "Show advanced settings" and st
    * "CMake Generator" = `Visual Studio 16 2019 Win64`
    * "Install directory" = `c:/work/vs2019-${name}/install`
    * "CMake exe" = `C:/Program Files/CMake/bin/cmake.exe`
  * SAVE changes!!!

[[/images/vs2019-cmake-setup.png|Sample cmake settings dialog]]

