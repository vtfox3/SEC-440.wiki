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

