# Idea
The general idea is to provide a safe and energy efficient room at HHZ.
Would it not be nice, when a room tells you, that students have forgotten to close the windows after class? 
Or the room reminds you to close the door, to protect the gadgets and staff in the room. 
Even better is, that the room helps you to manage its energy efficiency or even provides a comfortable room temperature for the following clases, by actions caused through sensor data.

# Scenario
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Scenario.png)

# Rules
We defined rules which causes events with our MQTT protocol:
* If Temperature < 20°C and Window is open -> Msg: Please close the window
* If Time > 20:00 and Window is open -> Msg: Please close the window
* If Temp > 25°C and Window is closed -> Msg: Please open the window
* If Temp > 27°C -> Msg: Switch off the heating system
* If Temo < 18°C -> Msg: Switch on the heating system
* If Time = 20:00 and Door is open -> Please close the doo