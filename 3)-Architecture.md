## Used Hardware

* **Controller**: Raspberry Pi 3 Model B

![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Raspberri%20Pi.jpg)
* **Gateway and Sensors**: EnOcean USB300 (868 MHz)
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/USBGateway.jpg)
* **Window/door magnet sensor**: Wireless magnet contact STM 250 (OEM)
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/WindorDoorSensor.jpg)
* **Temperature sensore**: NodOn-STP - 2-1-03 EnOcean-Sensor
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Temperatursensor.jpg)

## Architecture
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Hackerthon-ArchitecturnNew.jpg)

## IoT Platform core funktionality
Core functionality of an IoT Platform are described below:

### Device Management:
All window, door and temperature sensores are integrated directly. Students, professors or the janitor have access to our dashboard via our IP-adress(192.168.0.39) at the [HHZ](http://www.hhz.de/home/) in Böblingen. The dashboard is responsive, so it can be displayed on other devices like smartphones or tablets. Other devices can be easil integrated.

### Business Rules:
The  business rules of our IoT solution are described and defined in chapter 2) Service Design . The rules are implemented with NodeJS and runs on the Rasperry Pi. 

### Process Engine:
An e-mail will be send automatically when certain conditions are fullfilles and the sensor data matches with our defined rules.

### Data Service Integration:
Our window, door and temperature real-world data sensors and the lecture google calender are considered in our project this leads to a process of sending an email to the janitor automatically and display all informations on our dashboard. 
Data, networking,processes and the connection to the internet makes our project to a real IoT-project.
In future other services can be integrated e.g. every other sensor data of the building from other projects can be involved to our solution with their serivices and/or our rules can be extended. An app can be also implemented that informs the janitor or other responsible persons of the [HHZ](http://www.hhz.de/home/) with push-notifications instead of using the dashboard or sending an e-mail.





 