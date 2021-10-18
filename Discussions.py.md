Getting started with Discussions.py
```
from arcgishub.hub import Hub
myhub = Hub("url", "<username>", "<password>") 
```

**1. class Post()**
```
"""
Represents a Post within a Hub Discussion. 
The levels of privacy and permissions for posts are determined by the channels they belong in.
"""
```
**Attributes**
* id: Returns the post's id
* title: Returns the title of the post (if any)
* body: Returns the body of the post
* discussion: Returns the discussion URI that the post is related to
* creator: Returns the author of the post
* editor: Returns the editor of the post
* created: Returns the date and time of when the post was created
* updated: Returns the time and date when the post was most recently updated
* status: Returns the status of the post 
* geometry: Returns a property of GeoJSON if post is tied to a geography
* appInfo: Returns additional information about the post in specific app context
* channelId: Returns the channel where this post has been created in
* parentId: Returns a parent post ID if this post is a reply

**Methods**
* def update(self, body=None, title=None, discussion=None, geometry=None, appInfo=None):
        
        """
        Update a post by providing the fields that need to be updated.

        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        body                Optional string. Primary text content of the post
        ----------------    ---------------------------------------------------------------
        title               Optional string. Title of the post (usually used when creating
                            the initial post of a discussion)
        ----------------    ---------------------------------------------------------------
        discussion          Optional string. This should be a valid Discussion URI that is 
                            used to show a post's relation to platform content such as items, 
                            datasets, and groups. Example: hub://item/uuid
        ----------------    ---------------------------------------------------------------
        geometry            Optional string. Geometry property of GeoJSON spec. Note that 
                            the spec requires geometries projected in WGS84.
        ----------------    ---------------------------------------------------------------
        appInfo             Optional string. Generic field for application specific notes. 
                            For instance, this is used by Urban to encode a "topic" to posts.
        ================    ===============================================================


        Usage Example (Returns Post Object): 
        post = myHub.discussions.posts.get('itemid12345')
        post.update(title='this is my new title')
        >> <title:"this is my new title" creator:prod-pre-hub created:2021-08-25T20:37:20.440Z>
        """
* def delete(self):
        
        """
        Deletes a post. Only the author or admin can delete a post.
         
        Returns True if post was successfully deleted
        Returns False if post was not able to be deleted
            - May not be deleted is user is not post author AND user lacks permission to modify posts in channel

        Usage Example:
        post = myHub.discussions.posts.get('itemid12345')
        post.delete()
        >> True
        """
* def add_reaction(self, value):

        """
        Add a reaction to the post.

        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        value               Required string. Provide a reaction type such as "thumbs_up",
                            "heart", etc.   
        ================    ===============================================================

        Returns True if reaction was successfully added
        Returns False if reaction was not able to be added
            - Could result in 404: Post does not exist OR User lacks permission to read from post channel
            - Could result in 403: Reactions are disabled in post channel OR Specific reaction value is not allowed by post channel

        Usage Example:
        post = myHub.discussions.posts.get('itemid12345')
        post.add_reaction("thumbs_up")
        >> True
        """
* def delete_reaction(self, id):

        """
        Delete a reaction on the post.

        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        value               Required string. The ID of the reaction to be deleted.
        ================    ===============================================================

        Returns True if reaction was sucessfully deleted
        Return False if something went wrong creating a reaction
            - Reaction was not found
            - User is not the reaction author

        Usage Example: 
        post = myHub.discussions.posts.get('itemid12345')
        post.delete_reaction("reactionid12345")
        >> True
        """
**2. class PostManager()**
```
"""
Helper class for managing posts within a discussion. 
"""
```

**Methods**
* def search(self, max_posts=None):

        """
        Gets all the posts and returns in a paginated format.

        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        max_posts           Optional int. Number of posts to show since results are paginated.
                            Default value is -1 which will return all posts.
        ================    ===============================================================


        Usage Example:
        posts = myHub.discussions.posts.search(max_posts=3)
        >> [
                <title:"Title1" creator:prod-pre-hub created:2021-07-22T15:12:10.970Z>, 
                <title:"Hey" creator:prod-pre-hub created:2021-07-29T14:22:11.291Z>, 
                <title:"Discussion" creator:prod-pre-hub created:2021-08-16T17:50:33.956Z>
            ]
        """
* def get(self, id):

        """
        Gets a specific post by specifying the post's id.
        
        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        id                  Required string. The ID of the post to retrieve.
        ================    ===============================================================

        Usage Example:
        post = myHub.discussions.posts.get('itemid12345')
        >> <title:"My Title" creator:prod-pre-hub created:2021-09-04T04:00:18.957Z>
        """
* def add(self, postProperties):

        """
        Create a new post and add it to a discussion/channel.

        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        body                Required string. Primary text content of the post
        ----------------    ---------------------------------------------------------------
        title               Optional string. Title of the post (usually used when creating
                            the initial post of a discussion)
        ----------------    ---------------------------------------------------------------
        discussion          Optional string. This should be a valid Discussion URI that is 
                            used to show a post's relation to platform content such as items, 
                            datasets, and groups. Example: hub://item/uuid
        ----------------    ---------------------------------------------------------------
        geometry            Optional string. Geometry property of GeoJSON spec. Note that 
                            the spec requires geometries projected in WGS84.
        ----------------    ---------------------------------------------------------------
        appInfo             Optional string. Generic field for application specific notes. 
                            For instance, this is used by Urban to encode a "topic" to posts.
        ----------------    ---------------------------------------------------------------
        channelId           Required when not using access and groups. Specifies a channel 
                            that the post belongs to.
        ----------------    ---------------------------------------------------------------
        access              Required when not using channelId. This is the platform access 
                            level for the post. (Example: public, private, etc.)
        ----------------    ---------------------------------------------------------------
        groups              Required when not using channelId. This will be an array of 
                            platform group IDs used to designate private channels.
        ================    ===============================================================

        Usage Example:
        properties = {
            "access": "private",
            "groups": ["groupId12345"],
            "discussion": "hub://item/uuid",
            "title": "this is my title",
            "body": "hello there"
        }

        post = myHub.discussions.posts.add(properties)
        >> <title:"this is my title" creator:prod-pre-hub created:2021-08-25T20:37:20.440Z>
        """

**3. class Channel()**
```
"""
Represents a Channel within a Hub Discussion. 
These channels are used to house posts and provide permissions/access to groups/orgs.
"""
```
**Attributes**
* allowReply: Returns a boolean representing if replies are allowed on posts.
* allowAnonymous: Returns a boolean representing if anonymous users can create posts.
* softDelete: Returns a boolean showing if soft-delete strategy is on for posts, meaning that DELETE actions flag posts as deleted as opposed to permanent deletion.
* defaultPostStatus: Returns the status of a post when they are added to a channel
* allowReaction: Returns a boolean that shows if reactions are allowed on posts
* id: Returns the channel's id
* access: Returns a string that represents the platform level access for the channel
* orgs: Returns an array of org Ids used to define "org" and "public" channels
* groups: Returns an array of group Ids used to define "private" channels
* creator: Returns the creator of the channel
* editor: Returns the editor of the channel
* created: Returns the time and date of when the channel was created
* updated: Returns the time and date of when the channel was updated

**Methods**
* def update(self, allowReply=None, allowAnonymous=None, softDelete=None, defaultPostStatus=None, allowReaction=None, allowedReactions=None):

        """
        Update a channel by providing the fields that need to be updated. 
        Note: once a channel is created, its access, orgs, and groups configurations cannot be changed

        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        allowReply          Optional boolean. Determines whether replies can be made to posts.
        ----------------    ---------------------------------------------------------------
        allowAnonymous      Optional boolean. For public channels, determines whether 
                            unauthenticated users can create posts.
        ----------------    ---------------------------------------------------------------
        softDelete          Optional boolean. determines deletion policy for channel. 
                            When true, DELETE post operations will flag a post as deleted as 
                            opposed to SQL delete. soft deleted posts can be restored.
        ----------------    ---------------------------------------------------------------
        defaultPostStatus   Optional PostStatus ("pending", "approved", "rejected", "deleted", 
                            "hidden".). Initial status applied to posts in channel.
        ----------------    ---------------------------------------------------------------
        allowReaction       Optional boolean. Determines whether reactions can be created 
                            for posts in channel.
        ----------------    ---------------------------------------------------------------
        allowedReactions    Optional PostReaction ("thumbs_up", "thumbs_down", "thinking", 
                            "heart", "one_hundred", "sad", "laughing", "surprised"). 
                            Determines which reactions can be made for posts in channel. 
                            If null, all reactions can be made.
        ================    ===============================================================        

        Usage Example:
        channel = myHub.discussions.channels.get('itemid12345')
        channel.update(allowReply=False)
        >> <channel_id:"itemid12345" access:"public" groups:[] creator:"prod-pre-hub">
        """
* def delete(self):

        """
        Deletes a channel. Only the manager of the channel can delete it.
        All posts owned by that channel will also be deleted.
        
        Usage Example:
        channel = myHub.discussions.channels.get('itemid12345')
        channel.delete()
        >> True
        """
**4. class ChannelManager()**
"""
Helper class for managing channels for discussions. 
"""

**Methods**
* def search(self, max_channels=None):

        """
        Gets all the channels and returns in a paginated format.

        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        max_channels        Optional int. Number of channels to show since results are paginated.
        ================    ===============================================================


        Usage Example:
        channels = myHub.discussions.channels.search(max_posts=2)
        >>  [
                <channel_id:c1f592e6c6a84a37b94613df3683f5e5 access:"public" groups:[] creator:prod-pre-hub>, 
                <channel_id:e133ad215b2a4799883fad6b9f06b5c9 access:"public" groups:[] creator:prod-pre-hub>
            ]
        """
* def get(self, id):

        """
        Gets a specific channel by specifying the channel's id.
        
        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        id                  Required string. The ID of the channel to retrieve.
        ================    ===============================================================

        Usage Example:
        channel = myHub.discussions.channels.get('itemid12345')
        >> <channel_id:"itemid12345" access:"public" groups:[] creator:"prod-pre-hub">
        """
* def add(self, channelProperties):

        """
        ================    ===============================================================
        **Argument**        **Description**
        ----------------    ---------------------------------------------------------------
        access              Required string. Platform level access, can be any of the following:
                            org, private, public
        ----------------    ---------------------------------------------------------------
        groups              Required string array. Array of platform groupIds used to designate 
                            "private" channels
        ----------------    ---------------------------------------------------------------
        allowReply          Optional boolean, default: true. determines whether replies can 
                            be made to posts.
        ----------------    ---------------------------------------------------------------
        allowAnonymous      Optional boolean, default: false. For public channels, determines 
                            whether unauthenticated users can create posts.
        ----------------    ---------------------------------------------------------------
        softDelete          Optional boolean, default: true. determines deletion policy for 
                            channel. when true, DELETE post operations will flag a post as 
                            deleted as opposed to SQL delete. soft deleted posts can be restored.
        ----------------    ---------------------------------------------------------------
        defaultPostStatus   Optional string, default: "approved". Initial status applied to 
                            posts in channel. Possible inputs include: pending, approved, 
                            rejected, deleted, and hidden.
        ----------------    ---------------------------------------------------------------
        allowReaction       Optional boolean, default: true. determines whether reactions 
                            can be created for posts in channel.
        ----------------    ---------------------------------------------------------------
        allowedReactions    Optional string array, default null. determines which reactions
                            can be made for posts in channel. if null, all reactions can be 
                            made. Possible options for array include: "thumbs_up", 
                            "thumbs_down", "thinking", "heart", "one_hundred", "sad", 
                            "laughing", "surprised".
        ----------------    ---------------------------------------------------------------
        blockWords          Optional string array. not yet implemented. In the future, this 
                            will be used for words or phrases that can be used to automatically 
                            moderate posts.                
        ================    ===============================================================

        EXAMPLE RESPONSE:
        properties = {
            "access": "private",
            "groups": ["3ef"]
        }
        channel = myHub.discussions.channels.add(properties)
        >> <channel_id:"c1f592e6c6a84a37b94613df3683f5e5" access:"private" groups:["3ef"] creator:"prod-pre-hub">
        """