### Utility Functions
- Detach window5 from all connections
<pre>
jsPlumb.detachAll("window5");
</pre>
- Hide all window5's connections
<pre>
jsPlumb.hide("window5");
</pre>
- Hide all window5's connections endpoints
<pre>
jsPlumb.hide("window5", true);
</pre>
- Show all window5's connections
<pre>
jsPlumb.show("window5");
</pre>
- Show all window5's connections and endpoints.  Note that in the case that you call jsPlumb.show with two arguments, jsPlumb will also not make a connection visible if it determines that the other endpoint in the connection is not visible.
<pre>
jsPlumb.show("window5", hide);
</pre>
- Toggle the visibility of window5's connections
<pre>
jsPlumb.toggle("window5");
</pre>
- Force repaint of all of window5's connections
<pre>
jsPlumb.repaint("window5");
</pre>
- Force repaint of all of window5, window6 and window11's connections
<pre>
jsPlumb.repaint( [ "window5", "window6", "window11" ] );
</pre>
- Force repaint of every connection
<pre>
jsPlumb.repaintEverything();
</pre>
- Detach every connection that the given instance of jsPlumb is managing
<pre>
jsPlumb.detachEveryConnection();
</pre>
- Detach all connections from "window1"
<pre>
jsPlumb.detachAllConnections("window1");
</pre>
- Remove all Endpoints for the element 'window1', deleting their Connections.
<pre>
jsPlumb.removeAllEndpoints("window1");
</pre>
- Deletes every Endpoint managed by this instance of jsPlumb, deleting all Connections. This is the same as jsPlumb.reset(), effectively, but it does not clear out the event listeners list. 
<pre>
jsPlumb.deleteEveryEndpoint();
</pre>
- Deletes the given Endpoint and all its Connections. 
<pre>
jsPlumb.deleteEndpoint(endpoint);
</pre>
- Removes every endpoint, detaches every connection, and clears the event listeners list.  Returns jsPlumb instance to its initial state.  
<pre>
jsPlumb.reset();
</pre>
- Library-agnostic method to get a selector from the given selector specification.  This function is used mostly by the jsPlumb demos, to cut down on repeating code across the different libraries.  But perhaps you are writing something with jsPlumb that you also wisht to be library agnostic - this function can help you. The returned object, in each of jQuery, MooTools and YUI, has a ".each" iterator.
					<div class="code">
						<pre>var selector = jsPlumb.getSelector(".someSelector .spec");</pre>
					</div>					
				</li>
				<li>Set window1 to be not draggable, no matter what some jsPlumb command may request.
					<div class="code">
						<pre>jsPlumb.setDraggable("window1", false);</pre>
					</div>
				</li>
				<li>Set window1 and window2 to be not draggable, no matter what some jsPlumb command may request.
					<div class="code">
						<pre>jsPlumb.setDraggable(["window1","window2"], false);</pre>
					</div>
				</li>				
				<li>Initialises window1 as a draggable element (all libraries). Passes in an on drag callback
				<div class="code">
					<pre>jsPlumb.draggable("window1");</pre>
				</div>
				</li>
				<li>Initialises window1 and window2 as draggable elements (all libraries)
				<div class="code">
					<pre>jsPlumb.draggable(["window1","window2"]);</pre>
				</div>
				</li>
				<li>Initialises window1 as a draggable element (all libraries)
				<div class="code">
					<pre>jsPlumb.draggable("window1");</pre>
				</div>
				</li>
				<li>Initialises all elements with class 'window' as draggable elements (jQuery)
				<div class="code">
					<pre>jsPlumb.draggable($(".window"));</pre>
				</div>
				</li>
				<li>Initialises all elements with class 'window' as draggable elements (MooTools)
				<div class="code">
					<pre>jsPlumb.draggable($$(".window"));</pre>
				</div>
				</li>
				<li>Initialises all elements with class 'window' as draggable elements (YIU3)
				<div class="code">
					<pre>jsPlumb.draggable(Y.all(".window"));</pre>
				</div>
				</li>
				<li>Initialises window1 as a draggable element (jQuery)
				<div class="code">
					<pre>jsPlumb.draggable($("#window1"));</pre>
				</div>
				</li>
				<li>Initialises window1 as a draggable element (MooTools)
				<div class="code">
					<pre>jsPlumb.draggable($("window1"));</pre>
				</div>
				</li>
				<li>Initialises window1 as a draggable element (YUI3)
				<div class="code">
					<pre>jsPlumb.draggable(Y.one("window1"));</pre>
				</div>
				</li>