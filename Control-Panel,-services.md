## Control configuration/services for select applications

* Start/Stop SEP (Symantec Endpoint Protection): `"C:\Program Files (x86)\Symantec\Symantec Endpoint Protection\14.0.3897.1101.105\Bin\Smc.exe" [-stop|-start]`
* Windows 10 performance monitor: `perfmon /res`
* Windows 10 UAC: `C:\Windows\System32\UserAccountControlSettings.exe`
* Backups: `wbadmin start backup -backupTarget:g: "-include:C:\Program Files\bin,c:\users\107638\Documents,e:\Reference,e:\work" c:\users\me`
* Windows update: `wuapp.exe` or `wuauclt /detectnow`

## Start a control panel

```
   Control panel tool             Command
   -----------------------------------------------------------------
   Accessibility Options          control access.cpl
   Add New Hardware               control sysdm.cpl add new hardware
   Add/Remove Programs            control appwiz.cpl
   Configuration manager          control smscfgrc.cpl
   Date/Time Properties           control timedate.cpl
   Display Properties             control desk.cpl
   FindFast                       control findfast.cpl
   Fonts Folder                   control fonts
   Internet Properties            control inetcpl.cpl
   Joystick Properties            control joy.cpl
   Keyboard Properties            control main.cpl keyboard
   Microsoft Exchange             control mlcfg32.cpl
      (or Windows Messaging)
   Microsoft Mail Post Office     control wgpocpl.cpl
   Modem Properties               control modem.cpl
   Mouse Properties               control main.cpl
   Multimedia Properties          control mmsys.cpl
   Network Properties             control netcpl.cpl
                                  NOTE: In Windows NT 4.0, Network
                                  properties is Ncpa.cpl, not Netcpl.cpl
   Password Properties            control password.cpl
   PC Card                        control main.cpl pc card (PCMCIA)
   Printers Folder                control printers
   Regional Settings              control intl.cpl
   Scanners and Cameras           control sticpl.cpl
   Sound Properties               control mmsys.cpl sounds
   System Properties              control sysdm.cpl
   
   Control Panel                  control 
   NVidia nview.cpl
   Java   javacpl.cpl
```

* Ref: https://support.microsoft.com/en-us/kb/192806

### SyncBackSE

* http://www.2brightsparks.com/bb/viewtopic.php?t=7145
* Use Windows Resource Kit to fix rights:
```
cd c:\wrk\tools
ntrights -u sunergos\l107638 +r SeBatchLogonRight
```
* Run from command line: `"c:\program files (x86)\2brightsparks\syncbackse\syncbackse.exe" -m FullFileBackupC FullFileBackupE`

