1. Download and install raspbian lite as per https://www.raspberrypi.org/downloads/.
2. Install git: `sudo apt-get install git`
3. Install nodejs:
```
sudo curl -sL https://deb.nodesource.com/setup_6.x | sudo bash -
sudo apt-get install nodejs
```
4. Install xdrip-js: `git clone https://github.com/thebookins/xdrip-js.git`
5. `cd xdrip-js` and `sudo npm install`
6. `npm install git+https://github.com/thebookins/noble.git`
7. `sudo DEBUG=smp,transmitter,bluetooth-manager node example 40MSXE`
[[images/pairing.png]]
