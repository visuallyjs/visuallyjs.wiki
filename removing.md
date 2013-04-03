There are a number of different functions you can use to remove Connections and/or Endpoints.

### Connections

To remove a Connection, use `jsPlumb.detach`:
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
- the Connection was created via the mouse by a user on an element configured via `makeSource` which did had `deleteEndpointsOnDetach:false` set.