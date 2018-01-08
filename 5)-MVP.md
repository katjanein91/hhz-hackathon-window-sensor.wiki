The minimum viable product of our "Room Information Service" idea showing in the scenario consist of following:

* Room appointed with two magnet sensors at windows, one magnet sensor at the door and one temperature sensor
* Raspberry Pi and an EnOcean Gateway, which gets the sensor data
* HTML Dashboard for display the room state
* Integration of google calender of HHZ (connection with the internet)
* Email account to get the action notifications via email

At the end of the two days hackathon we succeeded to implement the core functions of our service: <br>
**Receive Sensor Data --> Display Sensor Data in a Dashboard --> Realize an automatically notification service**

For illustration that the hole workflow works we implemented following three rules:
* Send an email to the janitor with the notification to close the window, if the room temperature is <20°C and at least one window is open
* Send an email to the janitor with the notification to turn on the heater, if the room temperature is <20°C and all windows are closed
* Send an email to the janitor with the notification to close the window/door, if the time is greater than the end of the last event from the google calender of HHZ and window(s)/door is open


By using a smartphone, where the email account is registered, the janitor easily can be notified, when the room does not have its normal state.

This minimum viable product can simply be customized an be extended with more appointed sensors and rules like described in chapters "Service Design" and "Outlook".




