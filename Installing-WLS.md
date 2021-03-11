### Reference

* [Installation Instructions for WSL 2](https://docs.microsoft.com/en-us/windows/wsl/wsl2-install)
  * [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10#install-your-linux-distribution-of-choice)
* [WLS2 backport for 1903 and 1909](https://devblogs.microsoft.com/commandline/wsl-2-support-is-coming-to-windows-10-versions-1903-and-1909/)

Previously

* [Get WSL2 working on Windows 10](https://medium.com/swlh/get-wsl2-working-on-windows-10-2ee84ef8ed43)

### Enabling WLS on enterprise installs of Windows 10.

* You must have Administrator access (R-account)
* Open a Power Shell _as Administrator_
  * Windows key, begin typing `power`, right-click on _Power Shell_ and select _Run As Administrator_
* In the elevated _Power Shell_ [run these commands](https://docs.microsoft.com/en-us/windows/wsl/install-win10):
  * `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
  * `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
* Restart the PC.
* [Download a Distro](https://docs.microsoft.com/en-us/windows/wsl/install-manual#installing-your-distro) and install it.  
  * Open a Power Shell _as Administrator_ (R-account)
  ```
  cd $env:USERPROFILE\Downloads
  Add-AppxPackage ubuntu-1804.appx
  ```
  * Press the Windows key to open the menu.  A new icon for Ubuntu should be at the top of the list.  Select this item. 
    * A new window will open with the text `Installing, this may take a few minutes...`
    * You will be asked to create a user account (moniker, password)
* Details for **WSL version 2** are at https://docs.microsoft.com/en-us/windows/wsl/wsl2-install
  * From powershell or cmd, run `wsl -l -v` to see available distributions and versions.
  * To convert to wsl2: `wsl --set-version "Ubuntu-20.04" 2` (takes a few mintues).
* Add Ubuntu to WindowsTerminal
  * In the ubuntu windows, obtain the guid by running `uuidgen`
  * WindowsTerminal -> Settings -> Add a new profile to the list (example below).
    ```json
        {
            "guid": "{07b52e3e-de2c-5db4-bd2d-ba144ed6c273}",
            "hidden": false,
            "name": "Ubuntu-20.04",
            "source": "Windows.Terminal.Wsl",
            "startingDirectory": "//wsl$/Ubuntu-20.04/home/kellyt/"
        }
    ```
* Set the new wsl instance as the default.
  ```
  wsl.exe -l
  wsl.exe -s Ubuntu-20.04
  ```

### Basic WLS configuration for corporate environments (firewalls, blocked windows store)

* To allow `apt get` to function correctly you will need to teach it about any proxy settings used at your site. 
 I needed to create `/etc/apt/apt.conf` (`sudo vi /etc/apt/apt.conf`) with the following content:
```
      Acquire::http::Proxy "http://proxyout.lanl.gov:8080/";
      Acquire::https::Proxy "http://proxyout.lanl.gov:8080/";
```
  * Use appropriate proxy information for you site.
* If permissions on `C:\Program Files\WindowsApps` are blocking you, try these two commands from an elevated permissions command prompt:
```
takeown /F "c:\Program Files\WindowsApps" /R /D Y
icalcs     "c:\Program Files\WindowsApps" /q /c /t /reset
```


### Installing basic developer software

* Basic fetch and install commands

```
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get update
sudo apt-get upgrade
sudo apt-get remove "emacs*"
sudo apt-get autoremove    
sudo apt-get install -y gnome-terminal meld emacs-lucid xterm net-tools
# sudo apt-get install -y ubuntu-desktop
sudo apt-get install -y build-essential gcc gfortran git pkg-config python python-dev unzip libtool
sudo apt-get install -y keychain autoconf autopoint texlive-full
# needed for cairo (x11)
sudo apt-get install -y libx11-dev libxcb-randr0-dev libxcb-xtest0-dev libxcb-xinerama0-dev libxcb-shape0-dev 
sudo apt-get install -y libxcb-xkb-dev libcairo2-dev librsvg2-dev librsvg2-bin
sudo apt-get install -y libjbig-dev libjpeg-dev libjpeg-turbo8-dev libjpeg8-dev liblzma-dev libtiff-dev libtiffxx5 gnutls-dev gnutls-bin
```

* Fix broken install of _meld_: `sudo apt-get install --reinstall meld gnome-icon-theme`

### More software setup for firewalled installations

* [Fix proxy issue for Git](https://coderwall.com/p/sitezg/force-git-to-clone-with-https-instead-of-git-urls)
  * `git config --global url."https://".insteadOf git://`

### Using spack to install packages needed for Draco development

* [setup ssh-keys](https://help.github.com/en/articles/connecting-to-github-with-ssh)
```
git clone git@github.com:spack/spack/ && cd spack/
export SPACK_ROOT=~/spack/
export PATH=$PATH:~/spack/bin
spack compilers
Create ~/.spack/modules.yaml from https://github.com/KineticTheory/spack_tools/blob/master/etc_spack/modules.yaml
Create ~/.spack/packages.yaml to point to already installed tools (autoconf, automake, bzip2, gettext, git, m4, perl, tar).
spack install lmod cmake numdiff ack htop gsl random123 openblas
spack install openmpi parmetis libquo caliper eospac@6.4.0 lcov
spack install llvm
```

### X11 support

* There are some issues with X11 right now.
* To enable X11 support, install [VcXsrv](https://sourceforge.net/projects/vcxsrv/) on Windows 10 and run it.
  * Alternatively: https://x410.dev/ (commercial software)
* Option 1: Disable X11 access controls.
  * When running VcXsrv, disable access controls with `-ac` 
  * `"C:\Program Files\VcXsrv\vcxsrv.exe" -multiwindow -ac`
  * `export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0`
  * `export LIBGL_ALWAYS_INDIRECT=1`
  * X11 will just work, but you may get flagged by security scanners.
* Option 2: Run sshd in the WSL2 and connect via Putty.
  * Setup sshd: `sudo vi /etc/ssh/sshd_config` and set `Port 222`
  * Start sshd: `sudo service ssh start`
  * Get the IP address of the WSL2 instance: `ifconfig`
  * Use Putty to connect to the IP address on port 222 with X11 forwarding.
* Issues
  * `libGL error: failed to load driver: swrast`
     ```console
     $ sudo ldconfig -p | grep -i gl.so
        libwayland-egl.so.1 (libc6,x86-64) => /lib/x86_64-linux-gnu/libwayland-egl.so.1
        libcogl.so.20 (libc6,x86-64) => /lib/x86_64-linux-gnu/libcogl.so.20
        libGL.so.1 (libc6,x86-64) => /lib/x86_64-linux-gnu/libGL.so.1
        libEGL.so.1 (libc6,x86-64) => /lib/x86_64-linux-gnu/libEGL.so.1    
     $ sudo mv /lib/x86_64-linux-gnu/libGL.so.1 /lib/x86_64-linux-gnu/libGL.so.1.bak
     ```

### Issues/Maintenance

* If wls fails to start, try
  * From Admin powershell: `restart-service vmms`
  * https://github.com/microsoft/WSL/issues/5401

* Update Linux kernel
  * You can also use `wsl.exe --update` to update the Linux kernel to the latest version, `wsl.exe --update --status` to view your current Linux kernel version and when it was last updated, and `wsl.exe --update --rollback` to roll back to an older version of the Linux kernel.

### More useful information

* [Initializing a newly installed distro](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro)
* [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
* [Manually download Windows Subsystem for Linux distro packages](https://docs.microsoft.com/en-us/windows/wsl/install-manual)
* [Windows 10 Is Getting a Built-in Linux Kernel](https://www.howtogeek.com/413564/windows-10-is-getting-a-built-in-linux-kernel/)
* https://utf9k.net/blog/emacs-wsl2-install/ 


***

Previous: [[Custom Software Settings]]