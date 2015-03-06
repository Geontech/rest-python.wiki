## Client Side

The following are some lessons learned in developing a more advanced set of UIs using our `rest-python` fork's features.  

### Do Not `delete` Objects

The way the client-side is written at this time, it has no sense of garbage collection.  Instead it caches restful references on-demand into a map/dictionary.  If in your client application (i.e., not a Waveform) you see an event signifying your `RedhawkDeviceManager` has gone down, for example, one might be inclined to do the following:

    // Removes the property/map entry from the listOfNodes object
    delete self.listOfNodes[devMgrId];

The next time this Node comes back online, the cache will return a useless model (partially undefined).  

In the future, we should probably look for a nice way to force a cache refresh.

### Extending the RedhawkDomain

It may make sense to extend the RedhawkDomain factory to represent your specific system(s).  Doing so allows for direct access to the Event message stream coming from the server so that the client-side model can update asynchronously without having to periodically call refresh.
