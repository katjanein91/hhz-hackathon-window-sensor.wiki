# Team
* Tim Spannagel
* Tiemo Bang
* Mehmetcan Korkmaz
* Katja Haas

# Goal
The overall aim of the project is to create an environment with things communicating with each other to support professors at teaching and students at learning.

The Project goal is to provide a service for the janitor of [Herman Hollerith Centre](http://www.hhz.de/master/services-computing/) that informs about the state of a room and if any action is required.

The following data is being evaluated therefore:
* **Window** state with magnetic, solar powered sensors
* **Door** state with magnetic, solar powered sensors
* **Temperature** with a solar powered sensor

Based on these data sources we created a dashboard for room 125 at the Herman Hollerith Centre on which the state can be checked manually. Furthermore we implemented rules which trigger a notification e.g. `if doors are open and temperature is below 20°C notify the janitor`.

## Benefit for janitor
* Support at preparation and postprocessing of the room
* Reliability of target state of the room

## Benefit for students and professors
* Well prepared room (room temperature etc.)
* No unintendend interruption of classes

# Organization
The project consist of following three phases to achieve the goal our team has set.

## Preparation
In the preparation phase two online meetings were organized.
In the first online meeting we discussed about possible service ideas to realize the overall aim of the IoT course. Therefore each team member searched some ideas, which where discussed in the online meeting. After brainstorming and discussions we determined to realize described idea in the top.

For a good organization of ideas sampling or definition of todos we create a trello board which we structured like a KANBAN system.

![](https://github.com/katjanein91/hhz-hackathon-window-sensor/blob/master/images/Trello.PNG)

## Hackathon
Same trello board were also used while hackathon. The MVP of the service idea were produced in two hackathon days in one office at the HHZ.
At the first hackathon day we start with a brainstorming about how to realize our idea. After definition a project plan and distribution of concrete tasks to each team member we start to work side by side. Appropriate the knowledge and expertise of each team member two teams were build which had following responsibilities.

### Technical Team
**Tiemo Bang**: Implementation of Backend <br>
**Tim Spannagel**: Implementation of Frontend

### Administrative Team
**Katja Haas**: Research, IT-Architecture <br>
**Mehmetcan Korkmaz**: Service Design, Presentation 

During the hackathon appeared challenges were been discussed and solved together. Working side by side in one office enabled us to discuss problems and find solutions without any delays.

## Dokumentation
During the hackathon we created a own github repository to document our results and the hole project. After the hackathon we finalized our documentation content and distribute the chapters to the respective team member to document.

The communication outside the hackathon happend over a WhatsApp group, which facilitated the agreement between the team members.

