For 2020, I will attempt to setup a Visual Studio 2019 developer environment for [Draco](https://github.com/lanl/Draco).  I will keep my notes here.

## Install VS2019

* Download and install the [Community Edition](https://visualstudio.microsoft.com/downloads/).
* A Visual Studio install provides 
  * python3 
  * git
  * cmake
* Hacks:
  * I had an issue where `VsDevCmd.bat` was printing a lot of Debug info to the screen and this caused VS to report failed builds.  To fix this, I edited these two files 
    * `C:\Program Files (x86)\Microsoft Visual Studio\2019\Preview\VC\Auxiliary\Build\vcvarsall.bat`

```diff
@REM Parse command line arguments.  This implementation does not care about
@REM argument order.
+if "%VSCMD_DEBUG%" GEQ "1" (
+    @echo [DEBUG:%~nx0] VSCMD_DEBUG = %VSCMD_DEBUG%. Reset to 0.
+)
+@set VSCMD_DEBUG=0
if "%VSCMD_DEBUG%" GEQ "1" (
    @echo [DEBUG:%~nx0] init with arguments '%*'
)
```

    * `C:\Program Files (x86)\Microsoft Visual Studio\2019\Preview\Common7\Tools\VsDevCmd.bat`

```diff
+@set VSCMD_SKIP_SENDTELEMETRY=0

@if NOT "%VSCMD_DEBUG%" GEQ "3" @echo off

@REM If in debug mode, we want to log the environment variable state
@REM prior to VSDevCmd.bat being executed. This is disabled by default
@REM and is enabled by setting [VSCMD_DEBUG] to some value.
-if "%VSCMD_DEBUG%" NEQ "" (
+if "%VSCMD_DEBUG%" NEQ "0" (
        @echo [DEBUG:%~n0] Writing pre-initialization environment to %temp%\dd_vsdevcmd16_preinit_env.log
        set > %temp%\dd_vsdevcmd16_preinit_env.log
)

@REM Dump the pre-initialization environment if debug level is 2 or greater (detailed or full trace).
---
@REM is disabled by default and will only be enabled by setting of [VSCMD_DEBUG]
@REM in the environment
-if "%VSCMD_DEBUG%" NEQ "" (
+if "%VSCMD_DEBUG%" NEQ "0" (
    @echo [DEBUG:%~n0] Writing post-execution environment to %temp%\dd_vsdevcmd16_env.log
    set > "%temp%\dd_vsdevcmd16_env.log"
)
```

  * Disable telemetry via `win/msvc2019-notelem.bat`. [link](https://gist.githubusercontent.com/zeffy/f0fe4be391a2f1a4246d0482bbf57c1a/raw/5f52e0175f9f7749a9569dceed65d7af4ed46026/VS16NoTelem.bat)

## Install TPLs

* [[TPL installs via vcpkg]]
* Random123 is available as a vcpkg at [KT's fork of vcpkg](https://github.com/kinetictheory/vcpkg).
* Some tools should be installed via Windows.
  * [Git](download-and-install-basic-tools#git)
  * For Autodoc: [Doxygen](download-and-install-basic-tools#doxygen) (also [Graphviz](download-and-install-basic-tools#doxygen) and [mscgen](download-and-install-basic-tools#doxygen))
  * [Numdiff](Install-TPLs-needed-by-Draco#numdiff)
  * gfortran via [MSYS2](download-and-install-basic-tools#msys2-shell)
  * [Meld](download-and-install-basic-tools#meld)
  * [Qt](download-and-install-basic-tools#qt)
  * For Git, CMake, Doxygen, gfortran numdiff, meld and qt, ensure these binaries are available via `%PATH%`.

[[/images/Win10-PATH-draco-tools.jpg|Sample PATH settings]]

## Workflow

* Modify the user environment so that we define the environment variable `work_dir`.  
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

## Useful Extensions

Recommended extensions for Visual Studio (Use the VS menu -> extensions -> manage)

* "ClangFormat" (allows quick inline formatting updates that meet the Draco style requirements)
* "Editor Guidelines by Paul Harrington" (visual column 80 indicator)
* Visual Studio Spell Checker
* Rewrap (meta-q paragraph fill like Emacs?)

## Updating python modules

* You may need to install python modules or upgrade pip.  This worked for me:
  * Open an "elevated" (Admin permissions) "x64 Native Tools Command Prompt for VS 2017" 
  * `python -m pip install --upgrade pip[--proxy http://myproxy.domain.gov:8080]`
  * I had issues with UTF-8, but followed [these instructions provide by eryksun (comment section)](https://stackoverflow.com/questions/35510743/error-while-upgrading-pip-unicodedecodeerror-utf-8-codec-cant-decode-byte) to fix it.
  * With the above upgraded, you can use `pip` to install packages or you can use the VS 2019 interface to add 'python environments.  See https://docs.microsoft.com/en-us/visualstudio/python/managing-python-environments-in-visual-studio?view=vs-2017#selecting-and-installing-python-interpreters.

## Useful Settings

* [IntelliSense Code Linter for C++](https://devblogs.microsoft.com/cppblog/intellisense-code-linter-for-cpp/)
* [Clang-tidy](https://devblogs.microsoft.com/cppblog/code-analysis-with-clang-tidy-in-visual-studio/)
* [Doxygen and XML Doc Comment support](https://devblogs.microsoft.com/cppblog/doxygen-and-xml-doc-comment-support/)
* Add VS2019 command prompt to [[WindowsTerminal]].
```json
        {
          "guid": "{1748ecca-abdd-4aa4-bcc4-9fca0d045be5}",
          "hidden": false,
          "name": "Visual Studio 2019 x64 Native Tools",
          "commandline": "cmd.exe /k C:/PROGRA~2/MIB055~1/2019/Preview/VC/AUXILI~1/Build/vcvars64.bat",
          "startingDirectory": "c:/work",
          "icon": "ms-appx:///ProfileIcons/{0caa0dad-35be-5f56-a8ff-afceeeaa6101}.png"
        }
```
