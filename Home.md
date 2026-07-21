Welcome to the xdrip-js wiki!

# Installing on Intel Edison
Follow these steps in this order

## Updating NodeJS
The version of Node that ships with some linux distributions is old. Here are the instructions for updating Node:

```
sudo apt-get remove nodered -y
sudo apt-get remove nodejs nodejs-legacy -y
sudo apt-get remove npm  -y # if you installed npm
sudo curl -sL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt-get install nodejs -y
```

## Installing xdrip-js
To install xdrip-js for production use, run the command `npm install --production` after cloning the repo.

Some useful tips for LE privacy [here](http://events.linuxfoundation.org/sites/events/files/slides/Doing%20Bluetooth%20Low%20Energy%20on%20Linux.pdf).

`btmgmt` allows setting privacy. [Here](https://urbanjack.wordpress.com/2014/06/05/how-to-set-bluez-into-ble-or-le-only-mode-ibeacon/) are some details about installing btmgmt. Also see [this](https://keptenkurk.wordpress.com/2016/03/26/connecting-the-medisana-bs440-bluetooth-scale-part-2/).

https://www.raspberrypi.org/forums/viewtopic.php?f=53&t=86963
