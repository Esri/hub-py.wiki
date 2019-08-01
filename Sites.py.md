Getting started with sites.py

```
from arcgishub.hub import Hub
myhub = Hub("url", "<username>", "<password>")  #url could be AGOL or ArcGIS Enterprise deployment
a_Site = myHub.sites.get(itemId)
```

** 1. class Site()**

    """
    Represents a site within a Hub. A site is a container for 
    web accessible content.
    """

**Attributes**

* itemid: Returns the item id of the site item
* title: Returns the title of the site item
* description: Getter/Setter for the site description
* owner: Returns the owner of the site item
* tags: Returns the tags of the site item
* url: Returns the url of the site

**Methods**

* def delete(self):


        """
        Deletes the site. If unable to delete, raises a RuntimeException.
        :return:
            A bool containing True (for success) or False (for failure). 
        .. code-block:: python
            USAGE EXAMPLE: Delete a site successfully
            site1 = myHub.sites.get('itemId12345')
            site1.delete()
            >> True
        """

Example to [delete a site](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Creating-open-data-site)

* def update(self, site_properties=None, data=None, thumbnail=None, metadata=None):


        """ Updates the site.
        .. note::
            For site_properties, pass in arguments for only the properties you want to be updated.
            All other properties will be untouched.  For example, if you want to update only the
            site's description, then only provide the description argument in site_properties.
        =====================     ====================================================================
        **Argument**              **Description**
        ---------------------     --------------------------------------------------------------------
        site_properties           Required dictionary. See URL below for the keys and values.
        ---------------------     --------------------------------------------------------------------
        data                      Optional string. Either a path or URL to the data.
        ---------------------     --------------------------------------------------------------------
        thumbnail                 Optional string. Either a path or URL to a thumbnail image.
        ---------------------     --------------------------------------------------------------------
        metadata                  Optional string. Either a path or URL to the metadata.
        =====================     ====================================================================
        To find the list of applicable options for argument site_properties - 
        https://esri.github.io/arcgis-python-api/apidoc/html/arcgis.gis.toc.html#arcgis.gis.Item.update
        :return:
           A boolean indicating success (True) or failure (False).
        .. code-block:: python
            USAGE EXAMPLE: Update a site successfully
            site1 = myHub.sites.get('itemId12345')
            site1.update(site_properties={'description':'Description for site.'})
            >> True
        """

Example to [update a site](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Creating-open-data-site)


** 2.class SiteManager()**

    """
    Helper class for managing sites within a Hub. This class is not created by users directly. 
    An instance of this class, called 'sites', is available as a property of the Hub object. Users
    call methods on this 'sites' object to manipulate (add, get, search, etc) sites.
    """

**Methods**


* def add(self, title, subdomain, groups=None):


        """ 
        Adds a new site.
        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        title               Required string.
        ---------------     --------------------------------------------------------------------
        subdomain           Required string.
        ---------------     --------------------------------------------------------------------
        group_id            Optional string. Represents open data group_id or initiative
                            collaboration group_id for initiative sites.
        ===============     ====================================================================
        :return:
           The site if successfully added, None if unsuccessful.
        .. code-block:: python
            USAGE EXAMPLE: Add an open data site in Hub successfully 
            site1 = myHub.sites.add(title='My first site', domain='first-site', group_id='4ef..')
            site1.item

        .. code-block:: python
            USAGE EXAMPLE: Add an initiative site successfully 
            initiative_site = initiative1.sites.add(title=title, domain=title, group_id='4ef..')
            site1.item
        """

Example to add [initiative site](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Creating-initiative-with-site) and [standalone site](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Creating-open-data-site)



* def clone(self, site, title=None):


        """
        Clone allows for the creation of a site that is derived from the current site.

        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        site                Required Site object of site to be cloned.
        ---------------     --------------------------------------------------------------------
        title               Optional String.
        ===============     ====================================================================
        :return:
           Site.
        """

Example to [clone a site in the same AGOL org](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Copy-a-site-within-the-same-org)


Example to [clone a site in another AGOL org](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Clone-site-to-another-AGOL-org)

Example to [clone a site from an enterprise to AGOL org](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Cloning-from-enterprise-to-AGOL)

Example to [clone a site from an AGOL to enterprise org](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Cloning-from-AGOL-to-Enterprise)



* def get(self, site_id):


        """ Returns the site object for the specified site_id.
        =======================    =============================================================
        **Argument**               **Description**
        -----------------------    -------------------------------------------------------------
        site_id                    Required string. The site itemid.
        =======================    =============================================================
        :return:
            The site object if the item is found, None if the item is not found.
        .. code-block:: python
            USAGE EXAMPLE: Fetch an initiative successfully
            site1 = myHub.sites.get('itemId12345')
            site1.item
        """

Example to [fetch a site] (https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Fetching-site)


* def search(self, title=None, owner=None, created=None, modified=None, tags=None):


        """ 
        Searches for sites.
        ===============     ====================================================================
        **Argument**        **Description**
        ---------------     --------------------------------------------------------------------
        title               Optional string. Return sites with provided string in title.
        ---------------     --------------------------------------------------------------------
        owner               Optional string. Return sites owned by a username.
        ---------------     --------------------------------------------------------------------
        created             Optional string. Date the site was created.
                            Shown in milliseconds since UNIX epoch.
        ---------------     --------------------------------------------------------------------
        modified            Optional string. Date the site was last modified.
                            Shown in milliseconds since UNIX epoch
        ---------------     --------------------------------------------------------------------
        tags                Optional string. User-defined tags that describe the site.
        ===============     ====================================================================
        :return:
           A list of matching sites.
        """

Example to [search a site](https://github.com/esridc/hub-py/blob/master/examples/For%20arcgishub/Working%20with%20Sites-Hub.ipynb#Searching-for-sites)
