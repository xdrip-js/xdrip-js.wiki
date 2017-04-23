Welcome to the xdrip-js wiki!

# Updating NodeJS
The version of Node that ships with Raspian is old (v0.10.something). Here are the instructions for updating Node on RPi:

```
sudo su -
apt-get remove nodered -y
apt-get remove nodejs nodejs-legacy -y
apt-get remove npm  -y # if you installed npm
curl -sL https://deb.nodesource.com/setup_5.x | sudo bash -
apt-get install nodejs -y
```