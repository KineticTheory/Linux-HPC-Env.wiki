# First login

* Update Microsoft Edge to newest version 
  * install extensions
    * Ad Block Plus
    * 1Password
    * Authenticator
    * PopupOff
    * DuckDuckGo privacy essentials - sets search to Duck Duck Go.
    * PrintFriendly and PDF
  * Settings
    * Review privacy settings
* Run Windows update and repeat until all up to date.

# Next set of customization

* do these: [[Windows-10-Tweaks]]
* Install [winget](https://github.com/microsoft/winget-cli) and use it to install these tools:
  * Browsers
    * Mozilla Firefox ESR
  * Multimedia
    * Amazon Music
    * Amazon Kindle
    * MP3Tag
    * VLC
  * File Archivers
    * 7-zip
  * Utilities
    * AutoHotKey
    * Everything, Everything toolbar
    * WinMerge
  * Media Tools
    * MakeMKV
    * MKVToolNix
  * Messaging
    * Discord
  * Developer
    * CMake
    * Doxygen
    * Git
    * Meld
    * Notepad++
    * PuTTY (if you want to use a PIV reader with putty, use [putty-cac](https://github.com/NoMoreFood/putty-cac) instead.
    * Windows Terminal
  * Graphics
    * Irfanview
    * Paint.NET
  * Gaming
    * GOG
    * Steam
  * Special install instructions for winget:
    * Download `appxbundle` from https://github.com/microsoft/winget-cli/releases
    * Open a powershell terminal
      * `cd %USERPROFILE%\downloads`
      * `Add-AppxPackage .\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.appxbundle`
      * `winget search terminal`
      * `winget install "Windows Terminal Preview"`
* If something didn't install correctly, try using [PatchMyPC](https://patchmypc.com/home-updater#download)
* Other installs
  * [Plex Media Server](https://www.plex.tv/media-server-downloads/)
  * [SpiderOak Backup](https://spideroak.com/opendownload/)
* Microsoft Store
  * Navigate to MyLibrary and install missing applications.
    * Bible by Olive Tree
    * HDHomeRun
    * HP Smart

# Privacy

* [Disable Web Search in Start Menu](https://www.bennetrichter.de/en/tutorials/windows-10-disable-web-search/)

# Updates

* [Disable Driver updates](https://www.windowscentral.com/how-disable-automatic-driver-updates-windows-10)
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\ExcludeWUDriversInQualityUpdate(DWORD32)=1`