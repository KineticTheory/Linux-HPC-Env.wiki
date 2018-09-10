## UAC

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System]
; "ConsentPromptBehaviorAdmin"=dword:00000002
"EnableLUA"=dword:00000001
; "PromptOnSecureDesktop"=dword:00000000
```

## TCP retrys

```
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\Tcpip\Parameters]
"tcpmaxdataretransmissions"=dword:00000016
```