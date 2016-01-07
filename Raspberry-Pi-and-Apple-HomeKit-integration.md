Source: [Raspberry Pi 2 and HomeKit](http://www.instructables.com/id/Raspberry-Pi-2-Homekit-from-zero-to-Hey-Siri/?ALLSTEPS)

I am copying most of the elements from the link above, just to understand the steps in the right way.

Step 1: install Debian Jessie

See my other Wikis

Step 2: Installing stuff

Login to the Pi with Terminal (Mac) or Putty (Windows)

`ssh pi@xxx.xxx.xxx.xxx`

Update the Pi:

`sudo apt-get update && upgrade`

Become superuser

`sudo su`

Install python-dev and python-pip

`apt-get install python-dev python-pip`

Install libavahi and libdnssd

`apt-get install libavahi-compat-libdnssd-dev`

Download and install the latest node

`wget http://node-arm.herokuapp.com/node_latest_armhf.deb`
`dpkg -i node_latest_armhf.deb`

Check node and npm version and installation

    node -v
    npm -v

Clone Homekit Bridge from github, and go into the HAP-NodeJS folder

    git clone https://github.com/KhaosT/HAP-NodeJS.git
    cd HAP-NodeJS

Install any missing modules and rebuild

    npm install -g node-gyp
    npm install node-persist && npm install srp && npm install mdns && npm install ed25519 && npm install curve25519 && npm install debug && npm install python-shell
    npm rebuild

