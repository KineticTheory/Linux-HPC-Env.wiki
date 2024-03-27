# First login

* Update Microsoft Edge to newest version 
  * install extensions
    * Ad Block Plus
    * 1Password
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
  * Developer
    * Windows Terminal
  * Special install instructions for winget:
    * Download `appxbundle` from https://github.com/microsoft/winget-cli/releases
    * Open a powershell terminal
      * `cd %USERPROFILE%\downloads`
      * `Add-AppxPackage .\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.appxbundle`
      * `winget search terminal`
      * `winget install "Windows Terminal Preview"`

# Privacy

* [Disable Web Search in Start Menu](https://www.bennetrichter.de/en/tutorials/windows-10-disable-web-search/)

# Updates

* [Disable Driver updates](https://www.windowscentral.com/how-disable-automatic-driver-updates-windows-10)
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\ExcludeWUDriversInQualityUpdate(DWORD32)=1`