# Idea
The general idea is to provide a safe and energy efficient room at HHZ, that reduces your effort to manage it.<br/>
Would it not be nice, when a room tells you, that students have forgotten to close the windows after class? 
Or the room reminds you to close the door, to protect the gadgets and staff in the room. 
Even better is, that the room helps you to manage its energy efficiency or even provides a comfortable room temperature for the following clases, by actions caused through sensor data.

# Scenario
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Scenario%20final.png)
1. Magnet sensors at windows and the door send status, if window/door is open or close.
2. Temperature sensor send actual room temperature.
3. Motion sensors send information about, if anybody is in the room.
4. Light sensors send information about, if any lights are on.

Over a Raspberry Pi 3 and an USB gateway the data will be shown in a dashboard on a website.
Send information in combination with some conditions will trigger actions like, send email notifications to janitor to close the door and the windows, when they are open and no motion data is sent. This is one of many use cases, where the janitor will be triggered by these information and conditions to do an action. In the following possible conditions, which trigger an action are summarized as rules.

# Rules
Here are some example rules which can easily be customized.
* If temperature < 20°C and window is open -> Msg: Please close the window
* If temperature > 25°C and heating is on -> Msg: Please turn of the heating
* If time later than 21 am and door is open -> Msg: Please close the door
* If no motion in the room and the lights are on -> Msg: Please turn off the lights
* If time > last event of HHZ google calender and window or door is open -> Msg: Please close window/door

These are some possible rules, which supports the janitor by his job. Without these rules and the automatically triggered notification actions, he had to check personally if these rules were complied.

# Value Proposition
![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Value%20Proposition%20final.PNG)

The Room Information Service supports the janitor of HHZ doing his job reliable and comfortable.
He always can be sure, if respective room is in the right status to any time, without checking it out personally. The service avoids following pains and provides following gains:
### Pains
* Extra effort through physical check of room status like: open windows or unlocked door after class
* Destroyed rooms caused by rain and windows, which where be forgotten open
* Waste of energy because of lights, which were not switched off

### Gains
* Reliability of closed windows and doors through dashboard, which shows the status of the room
* Minimum effort for manage and check room status


