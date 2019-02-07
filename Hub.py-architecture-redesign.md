1. Class Hub:
* Creates instance of a Hub based on org url (login credentials optional)

Hub specific properties:
* hub.siteId
* hub.org
* hub.initiatives - Returns list of {InitiativeIds + InitiativeNames} within 
* hub.events - Returns list of {EventIds + EventNames} within 

Initiative specific properties:
* initiative.url
* initiative.description
* initiative.indicators

Event specific properties:
* event.attendees
* event.description

2. Class InitiativeManager, EventManager, IndicatorManager:
* Allows for CRUD operations on each entity (refer to ContentManager, GroupManager, UserManager from `arcgis`)

E.g. methods for ..Manager classes:
Current methods:
* hub.initiative.search()
* hub.initiative.get()
* hub.event.search()
* hub.event.get()
* hub.indicator.add()
* hub.indicator.get()

Future methods:
* hub.initiative.add()
* hub.initiative.update()
* hub.initiative.delete()
* hub.event.add()
* hub.event.update()
* hub.event.delete()
* hub.indicator.update()
* hub.indicator.delete()