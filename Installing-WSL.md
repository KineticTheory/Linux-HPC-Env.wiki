### Reference

* [Installation Instructions for WSL 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

### Enabling WSL on enterprise installs of Windows 10.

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
* Add Ubuntu to WindowsTerminal
  * In the ubuntu windows, obtain the guid by running `uuidgen`
  * WindowsTerminal -> Settings -> Add a new profile to the list (example below).
    ```json
        {
            "guid": "{07b52e3e-de2c-5db4-bd2d-ba144ed6c273}",
            "hidden": false,
            "name": "Ubuntu-20.04",
            "source": "Windows.Terminal.Wsl"
        }
    ```
* Set the new wsl instance as the default.
  ```
  wsl.exe -l
  wsl.exe -s Ubuntu-20.04
  ```

### Basic WSL configuration for corporate environments (firewalls, blocked windows store)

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
  * If `apt` can't access the internet, try the following. [Ref](https://github.com/microsoft/WSL/issues/5420#issuecomment-646479747)
```
sudo mv /etc/resolv.conf /etc/resolv.conf.bak
sudo echo "nameserver 8.8.8.8" > /etc/resolv.conf
<run apt commands>
sudo rm /etc/resolv.conf && sudo mv /etc/resolv.conf.bak /etc/resolv.conf
```

* Normal update process

```
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get update
sudo apt-get upgrade
sudo apt-get autoremove    
sudo apt-get install -y gnome-terminal meld emacs-lucid xterm net-tools
# sudo apt-get install -y ubuntu-desktop
sudo apt-get install -y build-essential gcc gfortran git pkg-config python python-dev unzip libtool mesa-common-dev
sudo apt-get install -y keychain autoconf autopoint 
# newer versions of spack may require these tools to bootstrap itself
sudo apt-get install -y libssl-dev cmake binson python3 python3-distutils libpython3-dev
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
* First time setup
```
git clone git@github.com:spack/spack/ && cd spack
source share/spack/setup-env.sh 
spack compiler add
# Tell spack about packages that are already installed.  Creates ~/.spack/packages.yaml
spack external find
spack solve zlib
```
* Build normal dev tools
```
export SPACK_ROOT=~/spack/
export PATH=$PATH:~/spack/bin
spack compilers
# Create ~/.spack/modules.yaml from https://github.com/KineticTheory/spack_tools/blob/master/etc_spack/modules.yaml
# Create ~/.spack/packages.yaml to provide default settings for some packages
spack install lmod cmake numdiff ack htop gsl random123 openblas eospac lcov mscgen doxygen
spack install openmpi
spack install parmetis caliper libquo
```

### More Settings

* To enable X11 support, install [VcXsrv](https://sourceforge.net/projects/vcxsrv/) on Windows 10 and run it.
  * Rather than disabling access control on VcXSrv, you should use the `.Xauthority` file to share keys between your X11 clients and the VcXSrv X11 server. [Reference](https://stackoverflow.com/questions/66768148/how-to-setup-vcxsrv-for-use-with-wsl2)
  * After following the directions below to setup the `DISPLAY` variable, work in WSL bash shell to generate a new `.Xauthority` file and copy it to your Windows 10 profile directory.
    * `sudo apt install -y xauth coreutils gawk gnome-terminal`
    * `rm ~/.Xauthority && touch ~/.Xauthority`
    * `magiccookie=$(echo '{some-pass-phrase}'|tr -d '\n\r'|md5sum|gawk '{print $1}')`
    * `xauth add $DISPLAY . $magiccookie`
    * `cp ~/.Xauthority /mnt/c/Users/{WindowsUserName}/.`
  * Run the X11 server: `C:\Program Files\VcXsrv\vcxsrv.exe -multiwindow -clipboard -wgl -auth "c:\users\{WindowsUserName}\.Xauthority"`
* WSL version 1
  * In the WSL shell (or in .bash_profile) `export DISPLAY=:0`
  * Special access controls are not needed, just run vanilla VcXsrv.
* WSL version 2
  * Setup xauth to control X11 access
    * Ensure basic tools are available in WSL2: `sudo apt install -y xauth coreutils gawk gnome-terminal `
    * Remove and re-create `~/.Xauthority`
  * Punch a hole in the firewall for X11 and set the `DISPLAY` variable correctly.
    * Ref: https://stackoverflow.com/questions/61110603/how-to-set-up-working-x11-forwarding-on-wsl2
  * From an elevated Powershell: `Set-NetFirewallProfile -DisabledInterfaceAliases 'vEthernet (WSL)'`
  * From `.bashrc`: 
    * `export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0`
    * `export LIBGL_ALWAYS_INDIRECT=1`  
* or [WSL2 runs in a VM](https://medium.com/swlh/get-wsl2-working-on-windows-10-2ee84ef8ed43)
```
sudo apt-get install -y openssh-server
service ssh start
cat /etc/resolv.conf | grep nameserver
```
  * Edit `/etc/ssh/sshd_config`, set port to 222.
  * Use putty to ssh to the above IP address and port (forward X11).
* Maybe other settings too.  See https://github.com/microsoft/WSL/issues/4106#issuecomment-536616452

### FAQ

* Error: `Logon failure: the user has not been granted the requested logon type at this computer`
* Fixed by: `gpupdate /force`
  * While the above has always fixed the problem for me, another user reports that this command can help: `Restart-Services vmcompute`
* Limit memory used by WSL
  * Create `%USERPROFILE%/.wslconfig` with the content: 
```
[wsl2]
Memory = 4GB
Processors = 2
```

### More useful information

* Free up memory consumed by vmmem by running `wsl --shutdown`
* [Initializing a newly installed distro](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro)
* [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
* [Manually download Windows Subsystem for Linux distro packages](https://docs.microsoft.com/en-us/windows/wsl/install-manual)
* [Windows 10 Is Getting a Built-in Linux Kernel](https://www.howtogeek.com/413564/windows-10-is-getting-a-built-in-linux-kernel/)

## Fonts and prompts

* Install CascadiaCodePL.ttf to Linux
  * Copy `CascadiaCodePL.ttf` to `$HOME/.fonts` and then run `fc-cache -f -v`
  * Use Gnome-Terminal settings to select the new font.
* Powerline prompt
  * Install go: `sudo apt install golang-go`
  * Install powerline-go: `go get -u github.com/justjanne/powerline-go` (might need to set proxy first).
  * Add this to `.bashrc`
```bash
GOPATH=$HOME/go
function _update_ps1() {
    PS1="$($GOPATH/bin/powerline-go -error $?)"
}
if [ "$TERM" != "linux" ] && [ -f "$GOPATH/bin/powerline-go" ]; then
    PROMPT_COMMAND="_update_ps1; $PROMPT_COMMAND"
fi
```
  * Ref: [details](https://www.hanselman.com/blog/how-to-make-a-pretty-prompt-in-windows-terminal-with-powerline-nerd-fonts-cascadia-code-wsl-and-ohmyposh) and [github site](https://github.com/justjanne/powerline-go?WT.mc_id=-blog-scottha)

## Forward Pageant credentials to WSL2

* For this to work correctly, you will need to setup Pageant from putty-cac so that your ssh-keys and your PIV certificates are held and served up by pageant.
* You will need [a helper tool](https://github.com/BlackReloaded/wsl2-ssh-pageant) to can import ssh information from Pageant to WSL2's ssh-agent. 
* In your WSL2 session: 
  * `mkdir $HOME/bin && cd $_ && wget https://github.com/BlackReloaded/wsl2-ssh-pageant/releases/download/v1.3.0/wsl2-ssh-pageant.exe && chmod +x *.exe`
  * `sudo apt-get install socat iproute2`
* Instead of running ssh-agent or keychain, add the following script-let to `.bash_profile` to import your credentials:
```bash
export SSH_AUTH_SOCK="$HOME/.ssh/agent.sock"
if ! [[ $(ss -a | grep -q "$SSH_AUTH_SOCK") ]]; then
  rm -f "$SSH_AUTH_SOCK"
  if [[ -x "$HOME/bin/wsl2-ssh-pageant.exe" ]]; then
    (setsid nohup socat UNIX-LISTEN:"$SSH_AUTH_SOCK,fork" \
            EXEC:"$HOME/bin/wsl2-ssh-pageant.exe" >/dev/null 2>&1 &)
  else
    echo >&2 "WARNING: $wsl2_ssh_pageant_bin is not executable or not found."
  fi
fi
```


***

Previous: [[Custom Software Settings]]