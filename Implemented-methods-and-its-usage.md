## Hub.py 

You start by referencing a Hub to interact with and explore, using:

```myHub = Hub("community organization URL")```

Eg. ```myHub = Hub("https://cityxcommunity.maps.arcgis.com/home/index.html", username=None, password=None)```

Providing user credentials, though optional, allows you to access private content and make changes.


1. ```myHub.initiatives()```

gives a list of initiatives of this Hub along with necessary details of each initiative.


2. ```myHub.initiative_names()```

gives a list of names of every initiative within this Hub.


3. ```myHub.initiative_ids()```

gives a list of reference ids of every initiative within this Hub.


4. ```myHub.initiative_description(name=None)```

gives the description of the Initiative based on a match (if at all) on the name(title) string provided. Else, returns name and description of every Initiative.


5. ```myHub.initiative_search(initiative_id=None, name=None, created=None, modified=None, tags=None)```

returns details of matching initiative(s) based on one or more of the parameters provided. 
* `initiative_id` - ItemId of desired initiative
* `name` - Initiative name string provided. Eg. `name='Vision'` will return all initiatives with 'Vision' in their title.
* `created` - number of days within which an initiative was created. Eg. `created=30` returns initiatives created within the last month.
* `modified` - number of days within which an initiative was modified.
* `tags` - An individual tag or list of tags that match an initiative. Eg. `tags='Hub Initiative'` or `tags=['Hub Initiative', 'strategic', 'Home']`


6. ```myHub.events()```

gives a list of events created within this Hub along with necessary details of each event.


7. ```myHub.event_names()```

gives a list of names of every event within this Hub.


8. ```myHub.event_description(name=None)```

gives the description of the Event based on a match (if at all) on its name string provided. Else, returns name and description of every Event.


9. ```myHub.events_for_initiative(name)```

given the _exact_ name of the initiative, it returns all the events for that particular initiative.


10. ```myHub.event_search(name=None, location=None)```

returns details of matching event(s) based on one or more of the parameters provided. 
* `name` - Event name string provided. Eg. `name='Vision'` will return all events with 'Vision' in their title.
* `location` - Event location string provided. Eg. `location='DC'` will return all events with 'DC' in their location.


11. ```myHub.indicator_layers(initiative_id=None)```

returns `id`, `itemId`, `name`, `url`, and attribute `mappings` (if available) for every indicator (data) within this initiative.


12. ```add_derived_indicator(initiative_id, indicator_object)```

Given `initiative_id` and json object of the indicator to be updated ([reference](https://github.com/ArcGIS/Hub/blob/master/initiative.md#initiative-data-schema-version-20) for indicator structure), this will register a new indicator to your initiative apps.