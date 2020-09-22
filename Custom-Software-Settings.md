### WinGet

* https://www.howtogeek.com/674470/how-to-use-windows-10s-package-manager-winget/
* `winget install notepad++ vlc putty`

### Notepad++

* Make Notepad++ the default text editor
  * Open Notepad++ as an Administrator, Settings->Preferences->File Association->set em.
  * Close.
* Register the need for using proxyout.lanl.gov:
  * `cd /d c:\Program Files\Notepad++\updater`
  * `gup -options`
  * `proxy server: 192.12.184.19` (ip obtained by running 'tracert proxyout.lanl.gov')
  * `port: 8080`

### PuTTY/Pageant

* Create a shortcut to putty key loaded with pageant.
  * `C:\Users\107638\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\SSH Agent.lnk "C:\Program Files\PuTTY\pageant.exe" C:\Users\107638\Documents\ssh\id_rsa.ppk`

### Auto Hot Key

* Create shortcuts to Autohotkey macros to C:\Users\107638\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\

### Outlook
  
* Fix "red x for pictures"
  * Options -> Trust Center -> Settings -> Uncheck "don't download pictures..."    
* Misc fixes
  * Options -> Mail -> Spelling -> Ignore words/AutoCorrect fixes.
  * Options -> Mail -> Stationery -> uni-space font for plain text messages

### Microsoft Word

* Keyboard shortcut to paste as unformatted text.
  * Start Word -> Alt-F, t, c -> select Customize Ribbon -> Customize Keyboard Shortcuts
  * All Commands -> PasteTextOnly -> Assign new key: Ctrl+Shift+V.

### MikTex

* Download from https://miktex.org/download
* Fix proxy settings:
  * MikTeX Console -> Updates -> "Change..."
  * "Connection Settings..." button
  * Set proxy servers settings.
* Settings -> Change -> set proxy server.
  * Perform update
  * Start TeXworks
    * Edit -> Preferences -> Typesetting 
    * Add `$DRACO/environment/latex` (not sure this works, also set `TEXINPUTS`, `BSTINPUTS`, `BIBINPUTS` in environment variables).
    * Set Processing tools to "pdfLaTeX+MakeIndex+BibTeX
  * `BIBINPUTS=c:\work\imcdoc.git\manuals\physics_manual;C:\work\imcdoc.git\bib;C:\work\draco\environment\bibfiles`
  * `TEXINPUTS=C:\work\imcdoc.git\sty;c:\work\draco\environment\latex`
  * `BSTINPUTS=C:\work\imcdoc.git\bib;C:\work\draco\environment\bibtex`
  * (needed to run cmd and then run miktex-texworks.exe from cmd prompt?)
        
### Windows Terminal

* https://docs.microsoft.com/en-us/windows/terminal/
* Install via [WinGet](https://github.com/KineticTheory/Linux-HPC-Env/wiki/Custom-Software-Settings/_edit#winget) or WindowsStore
  ```
  winget install -e Microsoft.WindowsTerminal
  or
  Add-AppxPackage windowsterminal.appx
  ```
* Settings:
  ```
    "profiles":
    {
      "defaults": {
        // Put settings here that you want to apply to all profiles.
        "fontSize": 9
      },
      "list": [
        {
          // Make changes here to the powershell.exe profile.
          "guid": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",
          "name": "Windows PowerShell",
          "commandline": "powershell.exe",
          "hidden": false
        },
        {
          // Make changes here to the cmd.exe profile.
          "guid": "{0caa0dad-35be-5f56-a8ff-afceeeaa6101}",
          "name": "Command Prompt",
          "commandline": "cmd.exe",
          "hidden": false
        },
        {
            "guid": "{07b52e3e-de2c-5db4-bd2d-ba144ed6c273}",
            "hidden": false,
            "name": "Ubuntu-20.04",
            "source": "Windows.Terminal.Wsl"
        }
      ]
    },
  ```
* Archived:
  * Install Chocolatey
    * Open Powershell in Admin mode
    * `Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))`
    * `choco feature enable -n useFipsCompliantChecksums`
  * Install `microsoft-windows-terminal` via choco
    * Open Powershell in Admin mode
    * `choco install microsoft-windows-terminal` (or `choco upgrade microsoft-windows-terminal`)
    * Install location is `c:\Program Files\WindowsApps`.  Might need to fix permissions for this directory.
      ```console
      cd c:\Program Files
      takeown /F WindowsApps /R /D y
      icacls WindowsApps /t /grant ${USER}:F
      ```
      * I have had some trouble setting permissions for the whole `WindowsApps` folder so you might need to restrict the above command to `C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_*`
    * Create a shortcut to WindowsTerminal.exe (`c:\Program Files\WindowsApps\Microsoft.WindowsTerminal*\WindowsTerminal.exe`)
### Edge Chromium

https://www.ghacks.net/2020/01/15/10-tips-to-get-started-with-the-new-chromium-based-microsoft-edge-browser/

* [Chrome Extensions](https://chrome.google.com/webstore/category/extensions)
* [Edge Extensions](https://microsoftedge.microsoft.com/addons/category/Edge-Extensions?hl=en-US)

### dnGrep

* https://www.ghacks.net/2020/01/22/dngrep-is-an-open-source-tool-that-can-search-for-text-inside-documents/

***

Previous: [[Windows 10 Tweaks]], Next: [[Installing WLS]]