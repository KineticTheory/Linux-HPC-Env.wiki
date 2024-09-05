### Reference

* [Installation Instructions for WSL 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

```
PS1> wsl --install --web-download Ubuntu-22.04
```


### Fixing issues

**General help pages**

* https://learn.microsoft.com/en-us/windows/wsl/troubleshooting
* https://learn.microsoft.com/en-us/windows/wsl/wsl-config

<details>
<summary>Set proxy for apt-get</summary>

To allow `apt get` to function correctly you will need to teach it about any proxy settings used at your site. 
I needed to create `/etc/apt/apt.conf` (`sudo vi /etc/apt/apt.conf`) with the following content:
```
      Acquire::http::Proxy "http://proxyout.lanl.gov:8080/";
      Acquire::https::Proxy "http://proxyout.lanl.gov:8080/";
```
Use appropriate proxy information for you site.
</details>

<details>
<summary>Windows Explorer Integration</summary>

After starting a wsl session, you should be able to open `\\wsl$` in the windows file explorer. If this doesn't work try the solution provided at https://github.com/microsoft/WSL/issues/4027

```
D:\> cmd /c ver
Microsoft Windows [Version 10.0.18362.145]

D:\> cmd /c dir %windir%\System32\p9np.dll
 Directory of C:\WINDOWS\System32
06.02.2019  12:18 AM           101 688 p9np.dll
               1 File(s)        101 688 bytes

D:\> reg query HKLM\SYSTEM\CurrentControlSet\Control\NetworkProvider /s
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\NetworkProvider\HwOrder
    ProviderOrder    REG_SZ    P9NP,RDPNP,LanmanWorkstation,webclient
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\NetworkProvider\Order
    ProviderOrder    REG_SZ    P9NP,RDPNP,LanmanWorkstation,webclient
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\NetworkProvider\ProviderOrder
    LanmanWorkstation    REG_DWORD    0x7d0
    RDPNP    REG_DWORD    0x3e8
    webclient    REG_DWORD    0xbb8
    P9NP    REG_DWORD    0x1f4

D:\> reg query HKLM\SYSTEM\CurrentControlSet\Services\p9np /s
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\p9np
    Description    REG_EXPAND_SZ    @%systemroot%\system32\p9np.dll,-101
    DisplayName    REG_EXPAND_SZ    @%systemroot%\system32\p9np.dll,-100
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\p9np\NetworkProvider
    DeviceName    REG_SZ    \Device\P9Rdr
    DisplayName    REG_EXPAND_SZ    @%systemroot%\system32\p9np.dll,-100
    Name    REG_SZ    Plan 9 Network Provider
    ProviderPath    REG_EXPAND_SZ    %SystemRoot%\System32\p9np.dll
	
D:\> reg query HKLM\SYSTEM\CurrentControlSet\Services\p9rdr /s
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\p9rdr
    DependOnService    REG_MULTI_SZ    RDBSS
    Description    REG_SZ    @%SystemRoot%\System32\drivers\p9rdr.sys,-101
    DisplayName    REG_SZ    @%SystemRoot%\System32\drivers\p9rdr.sys,-100
    ErrorControl    REG_DWORD    0x1
    ImagePath    REG_EXPAND_SZ    System32\drivers\p9rdr.sys
    Start    REG_DWORD    0x3
    Type    REG_DWORD    0x1
```
</details>

<details>
<summary>No network access from WSL session</summary>

There are many things that can cause this problem.  The most robust work-around right now is using the [wsl-vpnkit](https://github.com/sakai135/wsl-vpnkit).
</details>

### Installing basic developer software

<details>
<summary>Update instance with apt-get</summary>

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
sudo apt-get install -y keychain autoconf autopoint finger
# newer versions of spack may require these tools to bootstrap itself
sudo apt-get install -y libssl-dev cmake bison python3-distutils libpython3-dev
# needed for cairo (x11)
sudo apt-get install -y libx11-dev libxcb-randr0-dev libxcb-xtest0-dev libxcb-xinerama0-dev libxcb-shape0-dev 
sudo apt-get install -y libxcb-xkb-dev libcairo2-dev librsvg2-dev librsvg2-bin
sudo apt-get install -y libjbig-dev libjpeg-dev libjpeg-turbo8-dev libjpeg8-dev liblzma-dev libtiff-dev libtiffxx5 gnutls-dev gnutls-bin
# Convenience tools that KT uses.
sudo apt-get install -y gitk emacs-nox golang-go meld
```
* Fix broken install of _meld_: `sudo apt-get install --reinstall meld gnome-icon-theme`
</details>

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
```
* Build normal dev tools
```
spack install lmod cmake numdiff ack htop gsl random123 openblas eospac lcov mscgen doxygen
spack install openmpi
spack install parmetis caliper libquo
```

### FAQ

* Error: `Logon failure: the user has not been granted the requested logon type at this computer`
  * Fixed by: `gpupdate /force`
  * While the above has always fixed the problem for me, another user reports that this command can help: `Restart-Services vmcompute`
* Configure WSL2 properties by creating `%USERPROFILE%/.wslconfig`:
  * [Advanced properties](https://learn.microsoft.com/en-us/windows/wsl/wsl-config#configuration-settings-for-wslconfig). Maybe try settings for networking and dns?
  * Example:

```
[wsl2]
Memory = 4GB
Processors = 2
```

* Firewall blocking dns/networking
  * SEP might be blocking the NAT communication. https://knowledge.broadcom.com/external/article/221329/endpoint-protection-firewall-blocks-netw.html.  Diagnose SEP issues by stopping SEP: `C:\Program Files\Symantec\Symantec Endpoint Protection\14.3.9681.7000.105\Bin64\Smc.exe -stop`.
  * WSL2 features (2024) that should help https://learn.microsoft.com/en-us/windows/wsl/networking
  * I have had success in fixing NAT/firewall issues by using the [wsl-vpnkit](https://github.com/sakai135/wsl-vpnkit).
* Free up memory in windows when WSL uses too much:
  * `wsl --shutdown`

## Fonts and prompts

* Install CascadiaCodePL.ttf to Linux
  * Copy `CascadiaCodePL.ttf` to `$HOME/.fonts` and then run `fc-cache -f -v`
  * Use Gnome-Terminal settings to select the new font.
* Powerline prompt
  * Install go: `sudo apt install golang-go`
  * Install powerline-go: `go install github.com/justjanne/powerline-go@latest` (might need to set proxy first).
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

## Move WSL2 virtual disk to another location

* Find the name of the WSL image: 

```
$ wsl --list`
`Ubuntu-24.04`
```

* Export the image to a backup location:

```
$ mkdir f:\WSL2-backups
$ wsl --export Ubuntu-24.04 F:\WSL2-backups\Ubuntu-24.04.tar
```

* Unregister the same distribution to remove it from the C: drive: `wsl --unregister Ubuntu-24.04`
* Import the distribution from the backup location:

```
$ mkdir F:\WSL2-images
$ wsl --import Ubuntu-24.04 F:\WSL2-images\Ubuntu-24.04\ F:\WSL2-backups\Ubuntu-24.04.tar
```

* By default Ubuntu will use root as the default user, to switch back to previous user go to the Ubuntu App Folder run command to set default user

```
$ cd %userprofile%\AppData\Local\Microsoft\WindowsApps
$ ubuntu2404.exe config --default-user <username>
```

***

Previous: [[Custom Software Settings]]