1. Download and install raspbian lite as per https://www.raspberrypi.org/downloads/. To enable ssh, add an empty file called 'ssh' at the root of the SD card. `sudo apt-get update; sudo apt-get upgrade; rapsi-config` as per usual.
2. Install git: `sudo apt-get install git`
3. Install nodejs:
```
sudo curl -sL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt-get install nodejs
```
4. Install xdrip-js: `git clone https://github.com/xdrip-js/xdrip-js.git`
5. `cd xdrip-js` and `sudo npm install`
7. `sudo DEBUG=smp,transmitter,bluetooth-manager node example 40MSXE`
[[images/pairing.png]]
8. add the pi user to the dbus security for bluetooth in `/etc/dbus-1/system.d/bluetooth.conf` by duplicating the root section and changing the user to pi. (See [this post](http://blog.mrgibbs.io/bluez-5-39-ble-setup-on-the-raspberry-pi/) for details.)
