Welcome to the xdrip-js wiki!

## Updating NodeJS
The version of Node that ships with Raspian is old (v0.10.something). Here are the instructions for updating Node on RPi:

```
sudo apt-get remove nodered -y
sudo apt-get remove nodejs nodejs-legacy -y
sudo apt-get remove npm  -y # if you installed npm
sudo curl -sL https://deb.nodesource.com/setup_5.x | sudo bash -
sudo apt-get install nodejs -y
```

## Installing xdrip-js
```
sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev
```