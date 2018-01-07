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
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Hackerthon-Architectur.jpg)

## IoT Platform core funktionality
Core functionality of an IoT Platform are described below:

### Device Management:
All window, door and temperature sensores are integrated directly. Students, professors or the janitor have access to our dashboard via our IP-adress(192.168.0.39) at the [HHZ](http://www.hhz.de/home/) in Böblingen. T
Home Assistant is the central node for all involved devices. All sensors and the Philips Hue are integrated directly, while mobile devices of students and lecturers are integrated via the Home Assistant REST API and the Telegram / web site frontend. New devices can easily be integrated.

### Business Rules:
The business rules of our IoT solution are split into Telegram-related rules (like reacting to user commands received by the Telegram bot) and other logic. Telegram-related rules are handled in a Python script that runs on the Raspberry Pi, whereas all other business rules are defined in the automations.yaml file and processed in Home Assistant.

### Process Engine:
 The correct sequence of process steps is ensured by using automations that only trigger when certain conditions are fulfilled.

### Data Service Integration:
Our solution considers real-world data sensors as well as social sensors (user input) from several sources, namely the web site and via Telegram. This multi-sided input enables flexible access and high convenience for the users as well as a sophisticated scoring.







 