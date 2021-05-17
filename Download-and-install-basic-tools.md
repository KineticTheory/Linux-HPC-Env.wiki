# Download and install Windows tools that support Draco development

## MSYS2 shell

* Linux shell and gfortran.  These tools are needed to build the Fortran portions of Draco. 
* Install [msys2](http://www.msys2.org/) and some GNU build tools.
  - After installing, run the msys2 shell  
  - Update the installation: `pacman -Syuu` (repeat as needed)
  - Update the package database: `pacman -Sy pacman`
    - Then run `pacman -Syuu` again.
  - For MinGW64 (64-bit/x86_64)
    - Install gcc: `pacman -S mingw-w64-x86_64-gcc`
    - Install gfortran: `pacman -S mingw64/mingw-w64-x86_64-gcc-fortran`
    - Install make: `pacman -S mingw64/mingw-w64-x86_64-make` --> `mingw64-make.exe`
    - Install gendef:  `pacman -S mingw-w64-x86_64-tools`
  - Example of searching for other packages: `pacman -Ss fortran` ==> mingw-w64-i686-gcc-fortran   
    - List all packages: `pacman -S -l`
* If you require a proxy server to access the internet, you may need the following additional settings in MSYS2. You might need to do this before the above `pacman` commands will work properly.
  * Edit `~/.bash_profile` and add appropriate values for
    * `HTTPS_PROXY="http://myproxy.domain.com:8080/"`
    * `HTTP_PROXY="http://myproxy.domain.com:8080/"`
    * `http_proxy="http://myproxy.domain.com:8080/"`
  * Edit `~/.wgetrc` and add these two lines
    * `use_proxy=yes`
    * `http_proxy=http://myproxy.domain.com:8080/`
  * Edit `c:/msys2/etc/pacman.conf` and uncomment line 19 (wget)
  * Close and restart the MSYS2 shell.
* Add `c:\msys64\mingw64\bin` to `PATH` so that CMake and Visual Studio can find `gfortran.exe`.

## MPI

* Download and install [Microsoft MPI](https://www.microsoft.com/en-us/download/details.aspx?id=57467)
* There are two installers required: (1) the end-user runtime and (2) the SDK.
* See https://github.com/KineticTheory/Linux-HPC-Env/wiki/Setup-Win32-development-environment for specialized installation instructions.

# Optional tools

* Use the following additional tools.  These are not required by Draco, but might be useful.

## Meld

* File and/or directory side-by-side comparisons
* http://meldmerge.org/

## Qt

* UI/Windowing framework.
* There are a couple of Draco applications that require Qt, but these applications are not known to be required by Projects that use Draco.
* https://www.qt.io/download-qt-installer

## Doxygen

* Most source files use Doxygen formatting for comments.
* https://sourceforge.net/projects/doxygen/files/snapshots/doxygen-1.8-svn/windows/
* MSCGEN - https://mcternan.me.uk/mscgen/
* Graphviz - https://graphviz.gitlab.io/download/
* Dia - http://dia-installer.de/
* Might need LaTeX to create inline HTML equations (see below)

## LaTeX

* Needed for building some Draco documentation. Might be needed for creating equations via Doxygen.
* MiKTeX - https://miktex.org/download
  * ensure `latex.exe` is found in `%PATH%`
* Ghostscript - https://ghostscript.com/download/gsdnld.html
  * ensure `gswin32c.exe` is found in `%PATH%`

## WinGet

* Download `appxbundle` from https://github.com/microsoft/winget-cli/releases
* Open a powershell terminal
  * `cd %USERPROFILE%\downloads`
  * `Add-AppxPackage .\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.appxbundle`
  * `winget search terminal`
  * `winget install "Windows Terminal Preview"`

## WindowsTerminal

* Use WinGet.
* Be sure to be logged in as admin user when installing or updating.  If WinApps permissions get corrupted, see [these instructions](https://superuser.com/questions/1288014/reset-default-acls-for-c-program-files-windowsapps).

## Links
* [Up - Main Wiki](https://github.com/KineticTheory/Linux-HPC-Env/wiki)
* Next - [[Setup Win32 development environment]]