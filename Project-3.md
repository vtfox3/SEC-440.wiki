[Group Wiki](https://github.com/vtfox3/SEC440-Malware-Group-/wiki)
## Ransomware Reflection:

Over the course of this project we ran into a host of issues, ranging from our entire WAN box breaking, to our network adapter somehow... uninstalling itself?  
This project turned out to be a lot more difficult than we originally thought it would be. We ran into some technical difficulties with the VM itself, which I've documented in our "issues" page on the group github.
I've never been great at scripting, but I had a pretty good time re-learning the python language. We ran into some challenges when it came to some of the technical aspects on this project, specifically figuring out how to decrypt the file. **_As of right now, this issue is still unresolved_** 

---
I finally got the encryption and decryption to work after a lot of troubleshooting and rewriting.  
  
I realized that I left the keygen within the encryption script when I recorded the demonstration, but I ended up separating keygen and encryption afterwards.  
  
I decided to use rsync to backup the secret.txt file (could also backup the entire folder but for this demonstration it proved unnecessary) to another machine on the network. So when the file gets encrypted, the original file is still intact on the other machine. 

---

# Timeline 

## 9/20:
* Researched ransomware python script concepts
* Researched asymmetric encryption concepts for python

## 9/27:
* Worked on creating python code for ransomware script and key generation in python

## 10/2:
* Worked on python script and fixing errors

## 10/3:
* Worked on python script and fixing errors + group and personal github

## 10/11:
* re-wrote all python scripts, got asymmetric encryption to work on files

## 10/12:
* decided on mitigation method, implemented it, and recorded video
* updated group github including importing new scripts and edited attacker + victim wiki's