### NOTE: I had to change the dns from 10.0.5.5 to 8.8.8.8 on fs01 to allow it to curl the website to grab the WAC download. I used [this guide](https://www.youtube.com/watch?v=fboPsTalDb8) to get it to work. The following commands are important:
* enter powershell
```
powershell
```
* enter the following - one per line
## Installation:  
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
