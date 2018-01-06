# Implementation Steps

## Step 1 Configure Raspberri Pi
First we downloaded and installed Raspbian Stetch (Version 4.9) on the SD card, the official supported operating system for our Raspberry Pi 3 Model B. 
[Raspbian stretch download](https://www.raspberrypi.org/downloads/raspbian/)
After that  we started the latest update of Raspian and Raspberry Pi firmware with:
* `sudo apt-get update`
* `sudo apt-get upgrade`
* `sudo apt-get install rpi-update`
* `sudo reboot`

## Step 2 Configure USB Gateway
We use USB Gateway 300 and connected it to our Raspberry Pi. To check if the USB is available we executed
* `lsusb`

Optional you can do a manual check with followin steps:
* `sudo stty -F /dev/ttyUSB0 57600`
* `sudo hexdump < /dev/ttyUSB0`

## Step 3 Install node EnOcean server template
We downloaded a template for a full enocean home auotmation server by cloning following repository:
* `https://github.com/Holger-Will/node-enocean-server-template.git`
than
* `cd node-enocean-server-template`
* `npm install`
* `cd webapp`
* `bower install`
* `cd ..`
* `node index.js`

You now have a very rudimentary enocean telegram monitor, a generic switch and a generic dimmer.
You can now edit webapp/index.html to create your very own personal home automation controller.
 
## Step 4 Create HTML Dashboard
We created a Dashboard with HTML,CSS and JavaScript/jQuery to display relevant data like Temerature and if the Door or Window is open or closed. After short brain storming a concept how the dashboard should like look was created.

### Paper Prototype
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Dashboard%20Paperprototype.PNG)
This was implemented like that:
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Dashboard.JPG)
Our Dashboard can be opened from [HHZ](http://www.hhz.de/home/) with following link: [Enocean Home Controller](http://192.168.0.39:3001/)

The calendar entry and the "action required" notification are placeholders. The calendar is currently crawled, but only used for the rule set. The janitor gets informed via email what kind of action is required.

By using the socket.io library, the website can be udpated without being reloaded. Therefor two events were defined in the server: 
* **init:** After the dashboard is loaded the current known sensor data is being called from the server to display the temperature and state of the windows and the door. 
* **knownData:** Everytime the server receives an EnOcean telegram it gets parsed. If the the data is from a registered sensor, the data is forwarded to the dashboard without further differentiation. The dashboard differentiates between window, door and temperature data and updates itself accordingly. The DOM-Elements are udpated by jQuery statements.

## Step 5 Implement MQTT
Furthermore we downloaded MQTT.js, a client library for the MQTT protocol with:
* `npm install mqtt --save`

## Step 6 Implement mail notification
To notify the Janitor, first of all we had to setup a mail account. We chose GMX as the provider as it was fairly easy to set up an account and call it from our javascript code via nodemailer.

* `npm install nodemailer --save`

 Therefor we had to specify the SMTP server including its port as well as our credentials. Due to a too high frequency of our test messages our account was suspected of spam and GMX blocked it. For the presentation another account was created. For productive usage an own SMTP server is recommended. 


`// create reusable transporter object using the default SMTP transport`
`var transporter = nodemailer.createTransport({`
`	host: 'mail.gmx.com',`
`	port: 587,`
`	tls: {`
`		ciphers:'SSLv3',`
`		rejectUnauthorized: false`
`	},`
`	debug:true,`
`	auth: {`
`		user: 'hhz_raum125@gmx.de',`
`		pass: ''`
`	}`
`});`


# Problems

## Day 1
* WLAN interface was not available because we first used EnOcean Pi TCM 310 GatewayCntroller
* Reading temperature data was hard, because of missing description of respecting node js modul

## Day 2
* Reading data was not successful, because the port was occupied by FHEM -> Deactivate FHEM ( in case you've installed FHEM)
* integrating googlemail wasn't successful. The setting "allow insecure applications" was overlooked. The problem was solved by switching to another mail provider (GMX).
* Too many test messages lead to a blocked mail account
