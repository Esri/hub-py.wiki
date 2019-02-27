## arcgishub.py 

You start by referencing a Hub to interact with and explore, using:

```myHub = Hub("enterprise/community organization URL", username=None, password=None)```

Eg. ```myHub = Hub("https://cityxcommunity.maps.arcgis.com/home/index.html", username=None, password=None)```

Providing user credentials, though optional, allows you to access private content and make changes.


1. ```myHub.events_map()```

plots the location of events of the Hub on an embedded map.


2. ```myHub.event_search(initiative_id=None, title=None, location=None, organizerName=None)```

returns details of matching event(s) based on one or more of the parameters provided. If no parameter is passed, it returns all the events for the hub.
* `initiative_id` - Events for initiative with given initiative_id. 
* `title` - Event title string. Eg. `title='Vision Zero'` will return events with 'Vision Zero' as their title.
* `location` - Event location string. Eg. `location='DC'` will return all events with 'DC' in their location.
* `organizerName` - Events organized by a particular organizer. 

3. ```myHub.indicator_add(initiative_id, indicator_object)```

adds a new indicator to the initiative apps given
* `initiative_id` - of the initiative
* `indicator_object` - dictionary for indicator json definition ([reference](https://github.com/ArcGIS/Hub/blob/master/initiative.md#initiative-data-schema-version-20) for indicator structure)

4. ```myHub.indicator_delete(initiative_id, indicator_id)```

deletes an existing indicator from an initiative given
* `initiative_id` - of the initiative
* `indicator_id` - id of existing indicator within initiative

5. ```myHub.indicator_get(initiative_id, indicator_id)```

returns `id`, `itemId`, `name`, `url`, and attribute `mappings` (if available) for every indicator (data) within this initiative.


6. ```myHub.indicator_search(initiative_id, indicator_id=None, url=None, itemId=None, name=None)```

returns details of matching indicator(s) based on one or more of the parameters provided. If no parameter is passed, it returns all the indicators for the initiative.
* `initiative_id` - _Required_ Initiative to search indicators within. 
* `indicator_id` - Id for indicator
* `url` - If applicable for indicator layer
* `itemId` - If applicable for indicator layer
* `name` - Name of the indicator.


7. ```myHub.initiative_add(initiative_properties, data=None, thumbnail=None, metadata=None, owner=None, folder=None)```

Adds a new initiative to the hub, given:
* `item_properties` - Required dictionary. See `item_properties` table ([here](https://esri.github.io/arcgis-python-api/apidoc/html/arcgis.gis.toc.html#arcgis.gis.ContentManager.add) for the keys and values.
* `data` - Optional string. Either a path or URL to the data.
* `thumbnail` - Optional string. Either a path or URL to a thumbnail image.
* `metadata`- Optional string. Either a path or URL to the metadata.
* `owner` - Optional string. Defaults to the logged in user.
* `folder` - Optional string. Name of the folder where placing item.


8. ```myHub.initiative_delete(initiative_id, force=False, dry_run=False)```

Deletes an existing initiative based on `initiative_id`
* `force` -Optional bool. Available in ArcGIS Enterprise 10.6.1 and higher. Force deletion is applicable only to items that were orphaned when a server federated to the ArcGIS Enterprise was removed accidentally before properly unfederating it. When called on other items, it has no effect.
* `dry_run` - Optional bool. Available in ArcGIS Enterprise 10.6.1 and higher.If True, checks if the item can be safely deleted and gives you back either a dictionary with details. If dependent items are preventing deletion, a list of such Item objects are provided.

9. ```myHub.initiative_get(initiative_id)```

returns the initiative

10. ```myHub.initiative_search(self, initiative_id=None, title=None, owner=None, created=None, modified=None, tags=None)```
returns details of matching initiative(s) based on one or more of the parameters provided. 
* `initiative_id` - ItemId of desired initiative
* `name` - Initiative name string provided. Eg. `name='Vision'` will return all initiatives with 'Vision' in their title.
* `created` - date created in UNIX format
* `modified` - date last modified in UNIX format
* `tags` - An individual tag or list of tags that match an initiative. Eg. `tags='Hub Initiative'` or `tags=['Hub Initiative', 'strategic', 'Home']`

11. ```myHub.initiative_update(initiative_id, initiative_properties=None, data=None, thumbnail=None, metadata=None)```

updates an existing initiative given
* `initiative_id` of the initiative
* `item_properties` - Required dictionary. See table below for the keys and values.
* `data` - Optional string. Either a path or URL to the data.
* `thumbnail` - Optional string. Either a path or URL to a thumbnail image.
* `metadata` - Optional string. Either a path or URL to the metadata.


12. ```add_derived_indicator(initiative_id, indicator_object)```



5. ```myHub.initiative_search(initiative_id=None, name=None, created=None, modified=None, tags=None)```

returns details of matching initiative(s) based on one or more of the parameters provided. 
* `initiative_id` - ItemId of desired initiative
* `name` - Initiative name string provided. Eg. `name='Vision'` will return all initiatives with 'Vision' in their title.
* `created` - number of days within which an initiative was created. Eg. `created=30` returns initiatives created within the last month.
* `modified` - number of days within which an initiative was modified.
* `tags` - An individual tag or list of tags that match an initiative. Eg. `tags='Hub Initiative'` or `tags=['Hub Initiative', 'strategic', 'Home']`