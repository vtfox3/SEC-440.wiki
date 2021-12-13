Pre-Setup:
* Start by creating a new AWS machine within the EC2 security group - add a new rule that allows TCP/5000 through -- refer to [this](https://github.com/vtfox3/SEC-440/wiki/Wireguard) for configuration instructions

## Oauth App Creation:
* In Github, go to Settings -> Developer Settings -> Oauth Apps -> New App
* Make a new app
  * Name the app appropriately -- I went with ``` oauth-f21 ```
  * Homepage URL ``` https://127.0.0.1:5000 ```
  * Callback URL ``` https://127.0.0.1:5000/callback ```
  * Generate and copy client secret to a safe place

---

## Creating the python app:
```
sudo apt update
sudo apt install -y build-essential python3-pip libffi-dev python3-dev python3-setuptools libssl-dev
sudo apt install python3.8-venv

mkdir oauth-lab
python3 -m venv venv
source venv/bin/activate
pip3 install wheel
```

---

## Requirements.txt file 
* Make this file within the /oauth-lab/ folder
```
requests==2.21.0
Flask==1.0.2
oauthlib==3.0.1
requests_oauthlib
pyOpenSSL==19.0.0
Flask-Login==0.4.1
```

* Install requirements.txt file
```
pip3 install -r requirements.txt
```
* Run app.py
```
python3 app.py
```

---

## Reflection:
### 12/10/2021:  
I've done this lab two times now, both times I've run into some major issues. The first time got through the entire setup only to find out I was unable to install wireshark. This put a block in completing the lab.
### Update 12/12/2021:  
This second time, at the very end of the semester, I'm running into a whole host of new issues. When I run ```python3 app.py``` I get traceback errors to lines within the file not being comprehendible. My code is exactly what it should be so I have no clue why this is. However this time I had no trouble installing wireshark :)
### Update 12/13/2021:  
My ```creds.json``` file was missing commas after each line, and I had placed comments at the top of the file which rendered it useless. DELETE comments from .json files before running!
Running ```app.py``` afterwards worked perfectly. Everything is good to go now, thanks Devin :)