**WARNING: These are very experimental instructions in the process of being refined, please don't try this unless you know what you do or until I have removed this warning.**

***

Source: [Raspberry Pi 2 and HomeKit](http://www.instructables.com/id/Raspberry-Pi-2-Homekit-from-zero-to-Hey-Siri/?ALLSTEPS)

I am copying most of the elements from the link above, just to understand the steps in the right way.

### Step 1: install Debian Jessie

See my other Wikis

### Step 2: Installing stuff

Login to the Pi with Terminal (Mac) or Putty (Windows)

    ssh pi@xxx.xxx.xxx.xxx

Update the Pi:

    sudo apt-get update && upgrade

Become superuser

    sudo su

Install python-dev and python-pip

    apt-get install python-dev python-pip

Install libavahi and libdnssd

    apt-get install libavahi-compat-libdnssd-dev

Download and install the latest node

    wget http://node-arm.herokuapp.com/node_latest_armhf.deb
    dpkg -i node_latest_armhf.deb

Check node and npm version and installation

    node -v
    npm -v

If it's not the latest, install the latest as follows:

    npm install npm@latest -g

Clone Homekit Bridge from github, and go into the HAP-NodeJS folder

    apt-get install git-core
    git clone https://github.com/KhaosT/HAP-NodeJS.git
    cd HAP-NodeJS

Install any missing modules and rebuild (make sure to copy the commands you can't see below)

    npm install -g node-gyp
    npm install node-persist && npm install srp && npm install mdns && npm install ed25519 && npm install curve25519 && npm install debug && npm install python-shell
    npm rebuild

### Step 3: add a new light accessory

    cd accessories
    nano myLight_accessory.js

Copy the following code:

    var PythonShell = require('python-shell');
    // HomeKit types required
    var types = require("./types.js")
    var exports = module.exports = {};
    
    var execute = function(accessory,characteristic,value){ console.log("executed accessory: " + accessory + ", and characteristic: " + characteristic + ", with value: " +  value + "."); }
    
    exports.accessory = {
      displayName: "Light 1",
      username: "1A:2B:3C:4D:5E:FF",
      pincode: "031-45-154",
      services: [{
        sType: types.ACCESSORY_INFORMATION_STYPE, 
        characteristics: [{
        	cType: types.NAME_CTYPE, 
        	onUpdate: null,
        	perms: ["pr"],
    		format: "string",
    		initialValue: "Light 1",
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Bla",
    		designedMaxLength: 255    
        },{
        	cType: types.MANUFACTURER_CTYPE, 
        	onUpdate: null,
        	perms: ["pr"], 
    		format: "string",
    		initialValue: "Oltica",
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Bla",
    		designedMaxLength: 255    
        },{
        	cType: types.MODEL_CTYPE,
        	onUpdate: null,
        	perms: ["pr"],
    		format: "string",
    		initialValue: "Rev-1",
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Bla",
    		designedMaxLength: 255    
        },{
        	cType: types.SERIAL_NUMBER_CTYPE, 
        	onUpdate: null,
        	perms: ["pr"],
    		format: "string",
    		initialValue: "A1S2NASF88EW",
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Bla",
    		designedMaxLength: 255    
        },{
        	cType: types.IDENTIFY_CTYPE, 
        	onUpdate: null,
        	perms: ["pw"],
    		format: "bool",
    		initialValue: false,
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Identify Accessory",
    		designedMaxLength: 1    
        }]
      },{
        sType: types.LIGHTBULB_STYPE, 
        characteristics: [{
        	cType: types.NAME_CTYPE,
        	onUpdate: null,
        	perms: ["pr"],
    		format: "string",
    		initialValue: "Light 1 Light Service",
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Bla",
    		designedMaxLength: 255   
        },{
        	cType: types.POWER_STATE_CTYPE,
        	onUpdate: function(value)
    	{ 
        		console.log("Change:",value);
        		if (value) {
    			PythonShell.run('light1.py', function (err) {
     				console.log('On Success');
    	 		});
        		} else {
        			PythonShell.run('light0.py', function (err) {
        				console.log("Off Success");
        				
        			});
        		}
        	},
        	perms: ["pw","pr","ev"],
    		format: "bool",
    		initialValue: false,
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Turn On the Light",
    		designedMaxLength: 1    
        },{
        	cType: types.HUE_CTYPE,
        	onUpdate: function(value) { console.log("Change:",value); execute("Test Accessory 1", "Light - Hue", value); },
        	perms: ["pw","pr","ev"],
    		format: "int",
    		initialValue: 0,
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Doesn’t actually adjust Hue of Light",
    		designedMinValue: 0,
    		designedMaxValue: 360,
    		designedMinStep: 1,
    		unit: "arcdegrees"
        },{
        	cType: types.BRIGHTNESS_CTYPE,
        	onUpdate: function(value) { console.log("Change:",value); execute("Test Accessory 1", "Light - Brightness", value); },
        	perms: ["pw","pr","ev"],
    		format: "int",
    		initialValue: 0,
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Doesn’t actually adjust Brightness of Light",
    		designedMinValue: 0,
    		designedMaxValue: 100,
    		designedMinStep: 1,
    		unit: "%"
        },{
        	cType: types.SATURATION_CTYPE,
        	onUpdate: function(value) { console.log("Change:",value); execute("Test Accessory 1", "Light - Saturation", value); },
        	perms: ["pw","pr","ev"],
    		format: "int",
    		initialValue: 0,
    		supportEvents: false,
    		supportBonjour: false,
    		manfDescription: "Doesn’t actually adjust Saturation of Light",
    		designedMinValue: 0,
    		designedMaxValue: 100,
    		designedMinStep: 1,
    		unit: "%"
        }]
      }]
    }



Rename the accessory, change the "username" a bit (looks MAC address, watch out the HEX rules)

Ctrl-X, Enter

### Step 4: control GPIO pins through Python files

    nano light1.py

Paste the below text:

    import RPi.GPIO as GPIO
    GPIO.setwarnings(False)
    
    GPIO.setmode(GPIO.BOARD)
    
    GPIO.setup(16, GPIO.OUT)
    
    GPIO.output(16, 1)

Ctrl-X, Enter

    nano light0.py

Paste the below text:

    import RPi.GPIO as GPIO
    GPIO.setwarnings(False)
    
    GPIO.setmode(GPIO.BOARD)
    
    GPIO.setup(16, GPIO.OUT)
    
    GPIO.output(16, 0)

Ctrl-X, Enter

Follow the instructions here: [Install wiringpi](https://github.com/guussie/PiDS/wiki/06.-Building-the-software)

Install WiringPi:

Source: https://projects.drogon.net/raspberry-pi/wiringpi/

	exit
	cd
	git clone git://git.drogon.net/wiringPi

If you have already used the clone operation for the first time, then

	cd wiringPi
	git pull origin

To build/install do this:

	./build

run the gpio command to check the installation:

	gpio -v
	gpio readall

Open another tab in Terminal or Putty and log in to your Pi.

Check the state of the GPIO pins:

    wiringpi readall

Go to the first Terminal or Putty window and run the first Python script:

    python light1.py

Go to the second Terminal window and check the GPIO pins again. Check the differences.

    wiringpi readall

Go to the first Terminal or Putty window and run the second Python script:

    python light0.py

Go to the second Terminal window and check the GPIO pins again. Check the differences.

    wiringpi readall

If everything looks OK, you can build:

    sudo su
    cd HAP*
    npm rebuild

Start the HomeKit Bridge.

    node Core.js

You should now be able to see the HomeKit Bridge working when you use the MyTouchHome app or another HomeKit app on your iPhone.

To add the Light Accessory, use pin code: 03145154

If everything is working properly, you can exit as superuser:

Ctrl-C

    exit

If you want to run the HomeKit Bridge on boot, do the following:

    cd
    cd HAP*
    sudo npm -g install forever

Test forever to run Core.js

    forever start Core.js

You can stop Core.js as follows:

    forever stop Core.js

Source for what follows: [Start at boot](http://www.slidequest.com/q/70ang)

If everything works properly, proceed as follows:

    cd /etc/init.d
    sudo nano homekit

Paste the following text:

    #!/bin/sh
    #/etc/init.d/homekit
    
    export PATH=$PATH:/usr/local/bin
    export NODE_PATH=$NODE_PATH:/usr/local/lib/node_modules
    
    case "$1" in
      start)
      exec forever --sourceDir=/home/pi/HAP-NodeJS -p Core.js
      ;;
    stop)
      exec forever stop --sourceDir=/home/pi/HAP-NodeJS Core.js
      ;;
    *)
      echo "Usage: /etc/init.d/homekit {start|stop}"
      exit 1
      ;;
    esac
    
    exit 0

Ctrl-X, Enter

Make the script executable:

    sudo chmod 755 /etc/init.d/homekit

Now make it start at boot automatically:

    sudo update-rc.d homekit defaults

If ever you want it to stop running at boor, do the following:

    sudo update-rc.d -f homekit remove
