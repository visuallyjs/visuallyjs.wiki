There are a number of different functions you can use to remove Connections and/or Endpoints.

### Connections

To remove a Connection, use `jsPlumb.detach`:
<pre>
var conn = jsPlumb.connect({ some params});
...
jsPlumb.detach(conn);
</pre>