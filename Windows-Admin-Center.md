### NOTE: I had to change the dns from 10.0.5.5 to 8.8.8.8 on fs01 to allow it to curl the website to grab the WAC download.
1. to change dns:
```
interface ip set dns "Ethernet0" static 8.8.8.8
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

4. After the install is done, on fs01 change the dns back to 10.0.5.5
```
interface ip set dns "Ethernet0" static 10.0.5.5
```

---

## Adding PC's

5. On one of the Windows machines open browser and go to ``` https://fs01.james.local:443 ```
* on here go to "+Add" --> "Servers" and enter server names (both windows machines [wks01 and mgmt01])

---

## AD-DS extensions

6. Add functionality 
* Click the gear button in the top right corner
* Scroll down to extensions and select the Active Directory extension and select install