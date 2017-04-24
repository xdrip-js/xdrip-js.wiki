Welcome to the xdrip-js wiki!

# Installing on Intel Edison
Follow these steps in this order

## Updating NodeJS
The version of Node that ships with jubilinux is old (v0.10.something). Here are the instructions for updating Node:

```
sudo apt-get remove nodered -y
sudo apt-get remove nodejs nodejs-legacy -y
sudo apt-get remove npm  -y # if you installed npm
sudo curl -sL https://deb.nodesource.com/setup_6.x | sudo bash -
sudo apt-get install nodejs -y
```

## Installing xdrip-js
```
sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev
```
This above doesn't seem to work; there may be a conflict with the version of bluez (5.37) already on the Edison. See [this](https://askubuntu.com/questions/723738/install-bluetooth-or-bluez-utils-packages-fails-using-bluez-5-37-or-bluez-4-101) for a possible lead.