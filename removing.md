There are a number of different functions you can use to remove Connections and/or Endpoints.

### Connections

#### Detaching a single connection

To remove a single Connection, use `jsPlumb.detach`:
<pre>
var conn = jsPlumb.connect({ some params});
...
jsPlumb.detach(conn);
</pre>
When you call `jsPlumb.detach` to remove a Connection, the Endpoints associated with that Connection may or may not also be deleted - it depends on the way the Connection was established. The Endpoints *will* be deleted under the following circumstances:

- you created the Connection using `jsPlumb.connect` and you did not set `deleteEndpointsOnDetach:false`.
- the Connection was created via the mouse by a user on an element configured via `makeSource` which did not have `deleteEndpointsOnDetach:false` set.

The Endpoints *will not* be deleted under the following circumstances:

- you created the Connection using `jsPlumb.connect` and you set `deleteEndpointsOnDetach:false`
- the Connection was created via the mouse by a user from an Endpoint registered with `addEndpoint`.
- the Connection was created via the mouse by a user on an element configured via `makeSource` which had `deleteEndpointsOnDetach:false` set.


#### Detaching Connections from an element

To detach all the Connections from some given element, use `jsPlumb.detachAllConnections`:

<pre>
jsPlumb.detachAllConnections(el, [params])
</pre>

**el** may be:
- a String representing an element id
- a DOM element
- a selector representing a single element

**params** is optional and may contain:
- **fireEvent** - whether or not to fire a disconnection event. The default is true.