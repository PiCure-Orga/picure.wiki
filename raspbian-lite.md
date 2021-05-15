This will guide you on how to get picure up and running on a vanilla raspbian-lite.

### Enable I2C and SHTC1 kernel driver
```bash
sudo raspi-config
4 - Interface options
P5 - Enable I2C
Yes
OK
```

```bash
sudo su
modprobe shtc1
echo shtc1 | sudo tee -a /etc/modules
exit
reboot 0
```

### Python and other software dependencies
```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install python3-pip git
cd ~
git clone https://github.com/mhupfauer/picure.git
cd picure
sudo pip3 install -r requirements.txt
export FLASK_APP=~/picure/core/__init__.py
flask run -h 0.0.0.0 &
```