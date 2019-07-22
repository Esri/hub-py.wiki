## arcgishub.py 

**1. class Hub()**


"""
    Entry point into the Hub module. Lets you access an individual hub and its components.
"""    

```

    from arcgis.gis import GIS
    gis = arcgis.gis.GIS("https://arcgis.com", "<username>", "<password>")
    myHub = gis.hub
    a_Initiative = myHub.initiatives.get(itemId)
    a_Indicators = a_Initiative.indicators.search()
    myEvents = myHub.events.search()
```

**OR for newer methods imported from `arcgishub`**

```
    from arcgishub.hub import Hub
    myhub = Hub("https://arcgis.com", "<username>", "<password>")
    a_Initiative = myHub.initiatives.get(itemId)
    a_Indicators = a_Initiative.indicators.search()
    myEvents = myHub.events.search()
```
"""

    ================    ===============================================================
    **Argument**        **Description**
    ----------------    ---------------------------------------------------------------
    url                 Required string. If no URL is provided by user while connecting 
                        to the GIS, then the URL will be ArcGIS Online.
    ----------------    ---------------------------------------------------------------
    username            Optional string as entered while connecting to GIS. The login user name 
                        (case-sensitive).
    ----------------    ---------------------------------------------------------------
    password            Optional string as entered while connecting to GIS. If a username is 
                        provided, a password is expected.  This is case-sensitive. If the password 
                        is not provided, the user is prompted in the interactive dialog.
    ================    ===============================================================

"""
    
**Properties**

* enterprise_orgId:  Returns the AGOL org id of the Enterprise Organization associated with this Hub.
* community_orgId: Returns the AGOL org id of the Community Organization associated with this Hub.
* enterprise_orgUrl: Returns the AGOL org url of the Enterprise Organization associated with this Hub.
* community_orgUrl: Returns the AGOL org url of the Community Organization associated with this Hub.

**Lazy Properties**

* initiatives: The resource manager for Hub initiatives. See :class:`~arcgis.apps.hub.InitiativeManager`.
* events: The resource manager for Hub events. See :class:`~arcgis.apps.hub.EventsManager`.
* sites: The resource manager for Hub sites. See :class:`~hub.sites.SiteManager`




**2. class Initiative()**


    """
    Represents an initiative within one's Hub. An Initiative supports 
    policy- or activity-oriented goals through workflows, tools and team collaboration.
    """

    
**Attributes**

* itemId: Returns the item id of the initiative item
* title: Returns the title of the initiative item
* description: Getter/Setter for the initiative description
* snippet: Getter/Setter for the initiative snippet
* owner: Returns the owner of the initiative item
* tags: Returns the tags of the initiative item
* initiative_url:  Returns the url of the initiative editor
* site_id: Returns the itemid of the initiative site
* site_url: Returns the url of the initiative site
* opendata_group_id: Returns the groupId for the content (open data) group
* collab_group_id: Returns the groupId for the content (open data) group


**Lazy Properties**

* indicators: The resource manager for an Initiative's indicators. See :class:`~arcgis.apps.hub.IndicatorManager`.
* sites: The resource manager for an Initiative's sites. See :class:`~hub.sites.SiteManager`.
* followers(community_gis=None): Fetches the list of followers for initiative, and the private followers if `community_gis` is provided as parameter.

**Methods**

* def delete(self):


        """
        Deletes the initiative. If unable to delete, raises a RuntimeException. To know if you can 
        safely delete the item, use the optional parameter 'dry_run'

        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        dry_run             Optional bool. Available in ArcGIS Enterprise 10.6.1 and higher.If
                            True, checks if the item can be safely deleted and gives you back
                            either a dictionary with details. If dependent items are preventing
                            deletion, a list of such Item objects are provided.
        ===============     ====================================================================

        :return:
            A bool containing True (for success) or False (for failure). 

        .. code-block:: python

            USAGE EXAMPLE: Delete an initiative successfully

            initiative1 = myHub.initiatives.get('itemId12345')
            initiative1.delete()

            >> True
        """

* def update(self, initiative_properties=None, data=None, thumbnail=None, metadata=None):
  
     
        """ 
        Updates the initiative.


        .. note::
            For initiative_properties, pass in arguments for only the properties you want to be updated.
            All other properties will be untouched.  For example, if you want to update only the
            initiative's description, then only provide the description argument in initiative_properties.


        =====================     ====================================================================
        **Argument**              **Description**
        ---------------------     --------------------------------------------------------------------
        initiative_properties     Required dictionary. See URL below for the keys and values.
        ---------------------     --------------------------------------------------------------------
        data                      Optional string. Either a path or URL to the data.
        ---------------------     --------------------------------------------------------------------
        thumbnail                 Optional string. Either a path or URL to a thumbnail image.
        ---------------------     --------------------------------------------------------------------
        metadata                  Optional string. Either a path or URL to the metadata.
        =====================     ====================================================================


        To find the list of applicable options for argument initiative_properties - 
        https://esri.github.io/arcgis-python-api/apidoc/html/arcgis.gis.toc.html#arcgis.gis.Item.update

        :return:
           A boolean indicating success (True) or failure (False).

        .. code-block:: python

            USAGE EXAMPLE: Update an initiative successfully

            initiative1 = myHub.initiatives.get('itemId12345')
            initiative1.update(initiative_properties={'description':'Create your own initiative to organize people around a shared goal.'})

            >> True
        """

**3.class InitiativeManager()**



    """
    Helper class for managing initiatives within a Hub. This class is not created by users directly. 
    An instance of this class, called 'initiatives', is available as a property of the Hub object. Users
    call methods on this 'initiatives' object to manipulate (add, get, search, etc) initiatives.
    """

**Methods**


* def add(self, title, description=None, site=None, data=None, thumbnail=None):


        """ 
        Adds a new initiative to the Hub.

        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        title               Required string.
        ---------------     --------------------------------------------------------------------
        description         Optional string. 
        ---------------     --------------------------------------------------------------------
        site                Optional Site object. 
        ---------------     --------------------------------------------------------------------
        data                Optional string. Either a path or URL to the data.
        ---------------     --------------------------------------------------------------------
        thumbnail           Optional string. Either a path or URL to a thumbnail image.
        ===============     ====================================================================

        :return:
           The initiative if successfully added, None if unsuccessful.

        .. code-block:: python

            USAGE EXAMPLE: Add an initiative successfully

            initiative1 = myHub.initiatives.add(title='Vision Zero Analysis')
            initiative1.item
        """

* def clone(self, initiative, title=None):


        """
        Clone allows for the creation of a site that is derived from the current site.

        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        initiative          Required Initiative object of site to be cloned.
        ---------------     --------------------------------------------------------------------
        title               Optional String.
        ===============     ====================================================================
        :return:
           Initiative.
        """

* def get(self, initiative_id):


        """ Returns the initiative object for the specified initiative_id.

        =======================    =============================================================
        **Argument**               **Description**
        -----------------------    -------------------------------------------------------------
        initiative_id              Required string. The initiative identifier.
        =======================    =============================================================

        :return:
            The initiative object if the item is found, None if the item is not found.

        .. code-block:: python

            USAGE EXAMPLE: Fetch an initiative successfully

            initiative1 = myHub.initiatives.get('itemId12345')
            initiative1.item

        """

* def search(self, scope=None, initiative_id=None, title=None, owner=None, created=None, modified=None, tags=None):


        """ 
        Searches for initiatives.

        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        scope               Optional string. Defines the scope of search.
                            Valid values are official, community or all. Default is None.
        ---------------     --------------------------------------------------------------------
        initiative_id       Optional string. Initiative identifier.
        ---------------     --------------------------------------------------------------------
        title               Optional string. Return initiatives with provided string in title.
        ---------------     --------------------------------------------------------------------
        owner               Optional string. Return initiatives owned by a username.
        ---------------     --------------------------------------------------------------------
        created             Optional string. Date the initiative was created. In UNIX time.
        ---------------     --------------------------------------------------------------------
        modified            Optional string. Date the initiative was last modified. In UNIX time.
        ---------------     --------------------------------------------------------------------
        tags                Optional string. User-defined tags that describe the initiative.
        ===============     ====================================================================

        :return:
           A list of matching initiatives.
        """



**4.class Indicator()**


    """
    Represents an indicator within an initiative. Initiatives use Indicators to standardize 
    data sources for ready-to-use analysis and comparison. Indicators are measurements of a system 
    including features, calculated metrics, or quantified goals. 
    """

**Attributes**

* indicatorId: Returns the id of the indicator
* indicatorType: Returns the type (Data/Parameter) of the indicator
* optional: Status if the indicator is optional (True/False)
* url: Returns the data layer url (if configured) of the indicator
* name: Returns the layer name (if configured) of the indicator
* itemId: Returns the item id of the data layer (if configured) of the indicator
* mappings: Returns the attribute mapping from data layer (if configured) of the indicator
   
**Methods**

* def delete(self):


        """
        Deletes an indicator from the initiative

        :return:
            A bool containing True (for success) or False (for failure). 

        .. code-block:: python

            USAGE EXAMPLE: Delete an indicator successfully

            indicator1 = initiative1.indicators.get('streetCrashes')
            indicator1.delete()

            >> True
        """


* def get_data(self):


        """
        Retrieves the data associated with an indicator
        """

* def update(self, indicator_properties=None):


        """
        Updates properties of an initiative

        :return:
            A bool containing True (for success) or False (for failure). 

        .. code-block:: python

            USAGE EXAMPLE: Update an indicator successfully

            indicator1_data = indicator1.get_data()
            indicator1_data['optional'] = False
            indicator1.update(indicator_properties=indicator1_data)

            >> True

            Refer the indicator definition (`get_data()`) to learn about fields that can be 
            updated and their acceptable data format.

        """


**5. class IndicatorManager()**


     """
     Helper class for managing indicators within an initiative. This class is not created by users directly. 
     An instance of this class, called 'indicators', is available as a property of the Initiative object. Users
     call methods on this 'indicators' object to manipulate (add, get, search, etc) indicators of a particular
     initiative.
     """

"""

**Methods**

* def add(self, indicator_properties):


"""

        Adds a new indicator to given initiative.

        *Key:Value Dictionary Options for Argument indicator_properties*

        =================  =====================================================================
        **Key**            **Value**
        -----------------  ---------------------------------------------------------------------
        id                 Required string. Indicator identifier within initiative template
        -----------------  ---------------------------------------------------------------------
        name               Optional string. Indicator name
        -----------------  ---------------------------------------------------------------------
        type               Optional string. Valid values are Data, Parameter.
        -----------------  ---------------------------------------------------------------------
        optional           Required boolean
        -----------------  ---------------------------------------------------------------------
        definition         Optional dictionary. Specification of the Indicator - types, fields
        -----------------  ---------------------------------------------------------------------
        source             Optional dictionary. Reference to an API or collection of data along 
                           with mapping between schemas
        =================  =====================================================================

        :return:
           A bool containing True (for success) or False (for failure).

        .. code-block:: python

            USAGE EXAMPLE: Add an indicator successfully

            indicator1_data = {'id': 'streetCrashes', 'type': 'Data', 'optional':False}
            initiative1.indicators.add(indicator_properties = indicator1_data)

            >> True

        """

* def get(self, indicator_id):


        """ Returns the indicator object for the specified indicator_id.

        =======================    =============================================================
        **Argument**               **Description**
        -----------------------    -------------------------------------------------------------
        indicator_id              Required string. The indicator identifier.
        =======================    =============================================================

        :return:
            The indicator object if the indicator is found, None if the indicator is not found.

        """

* def search(self, indicator_id=None, url=None, itemId=None, name=None):


        """ 
        Searches for indicators within an initiative.

        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        indicator_id        Optional string. Indicator identifier.
        ---------------     --------------------------------------------------------------------
        url                 Optional string. url registered for indicator in `source` dictionary.
        ---------------     --------------------------------------------------------------------
        itemId              Optional string. itemId registered for indicator in `source` dictionary.
        ---------------     --------------------------------------------------------------------
        name                Optional string. name registered for indicator in `source` dictionary.
        ===============     ====================================================================

        :return:
           A list of matching indicators.
        """


**6.class Event()**


    """
    Represents an event in a Hub. A Hub has many Events that can be associated with an Initiative.
    Events are meetings for people to support an Initiative. Events are scheduled by an organizer 
    and have many attendees. An Event has a Group so that they can include content for preparation 
    as well as gather and archive content during the event for later retrieval or analysis.
    """

**Attributes**

* event_id: Returns the unique identifier of the event
* title: Returns the title of the event
* venue: Returns the location of the event
* address: Returns the street address for the venue of the event
* initiativeId: Returns the initiative id of the initiative the event belongs to
* siteId: Returns the site id of the initiative site
* organizerName: Returns the name of the organizer of the event
* organizers: Returns the name and email of the event organizers
* description: Returns description of the event
* startDate: Returns start date of the event in milliseconds since UNIX epoch
* endDate: Returns end date of the event in milliseconds since UNIX epoch
* creator: Returns creator of the event
* capacity: Returns attendance capacity for attendees of the event
* attendance: Returns attendance count for a past event
* access: Returns access permissions of the event
* isCancelled: Check if event is Cancelled
* geometry: Returns co-ordinates of the event location

**Methods**

* def delete(self)

        """
        Deletes an event
        :return:
            A bool containing True (for success) or False (for failure). 
        .. code-block:: python
            USAGE EXAMPLE: Delete an event successfully
            event1 = myhub.events.get(24)
            event1.delete()
            >> True
        """


* def update(self, event_properties):


        """
        Updates properties of an event
        :return:
            A bool containing True (for success) or False (for failure). 
        .. code-block:: python
            USAGE EXAMPLE: Update an event successfully
            event1 = myhub.events.get(id)
            event_properties = {'status': 'planned', description: 'Test'}
            event1.update(event_properties)
            >> True
        """

**7.class EventManager()**



    """
    Helper class for managing events within a Hub. This class is not created by users directly. 
    An instance of this class, called 'events', is available as a property of the Hub object. Users
    call methods on this 'events' object to manipulate (add, get, search, get_map etc) events 
    of a particular Hub. 
    """

**Methods**


* def add(self, event_properties):



        """
        Adds an event for an initiative.

        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        event_properties    Required dictionary. See table below for the keys and values.
        ===============     ====================================================================
        

        *Key:Value Dictionary Options for Argument event_properties*
        =================  =====================================================================
        **Key**            **Value**
        -----------------  ---------------------------------------------------------------------
        title              Required string. Name of event.
        -----------------  ---------------------------------------------------------------------
        description        Required string. Description of the event.
        -----------------  ---------------------------------------------------------------------
        initiaitve_id      Required string. Name label of the item.
        -----------------  ---------------------------------------------------------------------
        venue              Required string. Venue name for the event.
        -----------------  ---------------------------------------------------------------------
        address1           Required string. Street address for the venue.
        -----------------  ---------------------------------------------------------------------
        status             Required string. Access of event. Valid values are private, planned, public.
        -----------------  ---------------------------------------------------------------------
        startDate          Required start date of the event in milliseconds since UNIX epoch.
        -----------------  ---------------------------------------------------------------------
        endDate            Required end date of the event in milliseconds since UNIX epoch.
        -----------------  ---------------------------------------------------------------------
        isAllDay           Required boolean. Indicates if the event is a day long event.
        -----------------  ---------------------------------------------------------------------
        capacity           Optional integer. The attendance capacity of the event venue.
        -----------------  ---------------------------------------------------------------------
        address2           Optional string.  Additional information about event venue street address.
        -----------------  ---------------------------------------------------------------------
        onlineLocation     Optional string. Web URL or other details for online event.
        -----------------  ---------------------------------------------------------------------
        organizers         Optional list of dictionary of keys `name` and `contact` for each organizer's 
                           name and email. Default values are name and email of event creator.
        =================  =====================================================================

        :return:
            Event if successfully added.

        .. code-block:: python
            USAGE EXAMPLE: Add an event successfully
            event_properties = {
                'title':'Test Event',
                'description': 'Testing with python',
                'initiativeId': '43f..',
                'venue': 'Washington Monument',
                'address1': '2 15th St NW, Washington, District of Columbia, 20024',
                'status': 'planned',
                'startDate': 1562803200,
                'endDate': 1562889600,
                'isAllDay': 1
            }
            new_event = myhub.events.add(event_properties)
        """


* def search(self, initiative_id=None, title=None, venue=None, organizer_name=None):


        """ 
        Searches for events within a Hub.
        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        initiative_id       Optional string. Initiative itemid.
        ---------------     --------------------------------------------------------------------
        title               Optional string. Title of the event.
        ---------------     --------------------------------------------------------------------
        venue               Optional string. Venue where event is held.
        ---------------     --------------------------------------------------------------------
        organizer_name      Optional string. Name of the organizer of the event.
        ===============     ====================================================================
        :return:
           A list of matching indicators.
        """

* def get(self, event_id):


        """ Get the event for the specified event_id.
        =======================    =============================================================
        **Argument**               **Description**
        -----------------------    -------------------------------------------------------------
        event_id                   Required integer. The event identifier.
        =======================    =============================================================
        :return:
            The event object.
        """

* def get_map(self):


        """
        Plot all events for a Hub in an embedded webmap within the notebook.
        """