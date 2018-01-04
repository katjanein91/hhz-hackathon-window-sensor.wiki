# Team

* Tim Spannagel
* Tiemo Bang
* Mhemetcan Korkmaz
* Katja Haas

# Goal
The overall aim of the project is to create an environment with things communicating with each other to support professors at teaching and students at learning.

The Project goal is to provide a service for the facility manager, professors or students of [Herman Hollerith Centre](http://www.hhz.de/master/services-computing/) that informs about the state of a room and if any action is required.

The following data is being evaluated therefore:
* **Window** state with magnetic, solar powered sensors
* **Door** state with magnetic, solar powered sensors
* **Temperature** with a solar powered sensor
* **Events** with the HHZ Google calendar

Based on these data sources we created a dashboard for room 125 at the Herman Hollerith Centre on which the state can be checked manually. Furthermore we implemented rules which trigger a notification e.g. `if doors are open and temperature is below 20°C notify the janitor`.

# Benefit for janitor
* Support at preparation and postprocessing of the room
* Reliability of target state of the room

# Benefit for students and professors
* Well prepared room (room temperature etc.)
* No unintendend interruption of classes

# Organization


