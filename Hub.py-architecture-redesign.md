1. Class Hub:
* Creates instance of a Hub based on org url (login credentials optional)

Hub specific properties:
* hub.orgs
* hub.initiatives - Returns list of {InitiativeIds + InitiativeNames} within 
* hub.events - Returns list of {EventIds + EventNames} within 

Initiative specific properties:
* initiatives.url
* initiatives.description
* initiatives.names
* initiatives.indicators

Event specific properties:
* event.attendees
* event.description

2. Class InitiativeManager, EventManager, IndicatorManager:
* Allows for CRUD operations on each entity (refer to ContentManager, GroupManager, UserManager from `arcgis`)

E.g. methods for ..Manager classes:
Current methods:
* hub.initiatives.search()
* hub.initiatives.get()
* hub.events.search()
* hub.events.get()
* hub.indicators.add()
* hub.indicators.get()

Future methods:
* hub.initiatives.add()
* hub.initiatives.update()
* hub.initiatives.delete()
* hub.events.add()
* hub.events.update()
* hub.events.delete()
* hub.indicators.update()
* hub.indicators.delete()