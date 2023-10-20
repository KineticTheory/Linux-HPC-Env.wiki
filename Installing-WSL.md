### Reference

* [Installation Instructions for WSL 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

```
PS1> wsl --install Ubuntu-22.04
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
sudo apt-get install -y net-tools git pkg-config
# python is pre-installed with ubuntu-22
# sudo apt-get install -y python3 python-dev
sudo apt-get install -y build-essential gcc gfortran unzip libtool mesa-common-dev
sudo apt-get install -y keychain autoconf autopoint 
# newer versions of spack may require these tools to bootstrap itself
sudo apt-get install -y libssl-dev cmake bison python3-distutils libpython3-dev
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