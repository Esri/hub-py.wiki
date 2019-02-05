1. Class Hub:
* Creates instance of a Hub (inherits from GIS in `arcgis`)

Hub specific properties:
* hub.siteId
* hub.siteDomain
* hub.org
* hub.initiatives - Returns list of {InitiativeIds + InitiativeNames} within 
* hub.events - Returns list of {EventIds + EventNames} within 

2. Class InitiativeManager, EventManager, IndicatorManager:
* Allows for CRUD operations on each entity (refer to ContentManager, GroupManager, UserManager from `arcgis`)

E.g. methods for ..Manager classes:
Current methods:
* hub.initiative.search()
* hub.initiative.get()
* hub.event.search()
* hub.event.get()
* hub.indicator.add()
* hub.inidcator.get()

Future methods:
* hub.initiative.add()
* hub.initiative.update()
* hub.initiative.delete()
* hub.event.add()
* hub.event.update()
* hub.event.delete()
* hub.inidcator.update()
* hub.inidcator.delete()