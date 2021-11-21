## Prerequisites:  
* [[VM Cleanup]] is done
* [ADDS](https://github.com/vtfox3/tech-journal/wiki/WALKTHROUGH2) is working on mgmt01
---

Downloading Wireshark on xubuntu-lan isn't working for me - I get an error when I try to "sudo apt-get update" -- tried fixing it with this link https://askubuntu.com/questions/135932/apt-get-update-failure-to-fetch-cant-connect-to-any-sources but to no avail.

Ended up downloading it on Windows via command line using the following command 
```
$LocalTempDir = $env:TEMP; $ChromeInstaller = "ChromeInstaller.exe"; (new-object System.Net.WebClient).DownloadFile('http://dl.google.com/chrome/install/375.126/chrome_installer.exe', "$LocalTempDir\$ChromeInstaller"); & "$LocalTempDir\$ChromeInstaller" /silent /install; $Process2Monitor = "ChromeInstaller"; Do { $ProcessesFound = Get-Process | ?{$Process2Monitor -contains $_.Name} | Select-Object -ExpandProperty Name; If ($ProcessesFound) { "Still running: $($ProcessesFound -join ', ')" | Write-Host; Start-Sleep -Seconds 2 } else { rm "$LocalTempDir\$ChromeInstaller" -ErrorAction SilentlyContinue -Verbose } } Until (!$ProcessesFound)

```

---
## [[MGMT01]]

---

## [[WKS01]]

---

## [[FS01]]  
