Due to the limited time of our 2-Day-Hackathon there are a few open items remaining:

* Extend our service by integrating our google lecture calender (e.g. sending an e-mail if the lecture is done but the windows are still open)
* Implement a few more rules like: (TODO)
We defined rules which causes events with our MQTT protocol:
1. * If Temperature < 20°C and Window is open -> Msg: Please close the window
2. * If Time > 20:00 and Window is open -> Msg: Please close the window
3. * If Temp > 25°C and Window is closed -> Msg: Please open the window
4. * If Temp > 27°C -> Msg: Switch off the heating system
5. * If Temp < 18°C -> Msg: Switch on the heating system
6. * If Time > 20:00 and Door is open -> Please close the door

The connection and communication of devices with the combination of implemented rules provides following "Room Information Service for a facility manager" for example. In the following the "Value Proposition" of this service.

* Equip every other room of the building with sensors
* Extend our existing Dashboard with further sensor data
