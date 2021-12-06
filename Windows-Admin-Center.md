### NOTE: I had to the secondary dns of 8.8.8.8 on fs01 to allow it to curl the website to grab the WAC download.
1. to add secondary dns:
```
netsh interface ip add dns "Ethernet0" 8.8.8.8 index=2
```
  * I used [this guide](https://www.youtube.com/watch?v=fboPsTalDb8) to get it to work. The following commands are important:
2. enter powershell
```
powershell
```

---

## Installing Windows Admin Center:  
3. enter the following - one per line
```
$url = "https://aka.ms/WACDownload"
$ouput = "$PSScriptRoot\wc.msi"
Import-Module BitsTransfer
Start-BitsTransfer -Source $url -Destination $output
```
* Traverse to C:\\
```
msiexec /i wc.msi
```
This will open the windows installer

---

## Adding PC's

4. On one of the Windows machines open browser and go to ``` https://fs01.james.local:443 ```
* on here go to "+Add" --> "Servers" and enter server names (both windows machines [wks01 and mgmt01])

---

## AD-DS extensions

5. Add functionality 
* Click the gear button in the top right corner
* Scroll down to extensions and select the Active Directory extension and select install

---

## Enable Remote management
6. Click on MGMT01 server to gain access to it
* Open the Services app --> Windows Remote Management (you can use search bar) and start it. Do the same for Remote Desktop Services
7. Open Firewall app
* Enable inbound rules that allow Windows Remote Management - for wks01 change these rules locally on that box
* Enable inbound rules that allow Remote Desktop - locally on wks01 as well
* Enable Remote Desktop from an administrator account by going to Settings --> System --> Remote Desktop --> Select "Allow" and save (DO THIS WITHIN BOTH FS01 AND MGMT01 MACHINES VIA WAC)
* Reconnect with WAC and attempt using RDP