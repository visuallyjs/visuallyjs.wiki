<h3><a id="utilityFunctions">Utility Functions</a></h3>
			<ul>
				<li>Detach window5 from all connections
					<div class="code">
						<pre>jsPlumb.detachAll("window5");</pre>
					</div>
				</li>
				<li>Hide all window5's connections
					<div class="code">
						<pre>jsPlumb.hide("window5");</pre>
					</div>
				</li>
				<li>Hide all window5's connections endpoints
					<div class="code">
						<pre>jsPlumb.hide("window5", true);</pre>
					</div>
				</li>
				<li>Show all window5's connections
					<div class="code">
						<pre>jsPlumb.show("window5");</pre>
					</div>
				</li>
				<li>Show all window5's connections and endpoints.  Note that in the case that you call jsPlumb.show with two arguments, jsPlumb
				will also not make a connection visible if it determines that the other endpoint in the connection is not visible.
					<div class="code">
						<pre>jsPlumb.show("window5", hide);</pre>
					</div>
				</li>				
				<li>Toggle the visibility of window5's connections
					<div class="code">
						<pre>jsPlumb.toggle("window5");</pre>
					</div>
				</li>
				<li>Force repaint of all of window5's connections
					<div class="code">
						<pre>jsPlumb.repaint("window5");</pre>
					</div>
				</li>
				<li>Force repaint of all of window5, window6 and window11's connections
					<div class="code">
						<pre>jsPlumb.repaint( [ "window5", "window6", "window11" ] );</pre>
					</div>
				</li>
				<li>Force repaint of every connection
					<div class="code">
						<pre>jsPlumb.repaintEverything();</pre>
					</div>
				</li>
				<li>Detach every connection that the given instance of jsPlumb is managing
					<div class="code">
						<pre>jsPlumb.detachEveryConnection();</pre>
					</div>
				</li>
				<li>Detach all connections from "window1"
					<div class="code">
						<pre>jsPlumb.detachAllConnections("window1");</pre>
					</div>
				</li>
				<li>Remove all Endpoints for the element 'window1', deleting their Connections.
					<div class="code">
						<pre>jsPlumb.removeAllEndpoints("window1");</pre>
					</div>
				</li>	
				<li>Deletes every Endpoint managed by this instance of jsPlumb, deleting all Connections.
				This is the same as jsPlumb.reset(), effectively, but it does not clear out the event listeners list. 
					<div class="code">
						<pre>jsPlumb.deleteEveryEndpoint();</pre>
					</div>
				</li>
				<li>Deletes the given Endpoint and all its Connections. 
					<div class="code">
						<pre>jsPlumb.deleteEndpoint(endpoint);</pre>
					</div>
				</li>
				<li>Removes every endpoint, detaches every connection, and clears the event listeners list.  Returns jsPlumb instance to its initial state.  
					<div class="code">
						<pre>jsPlumb.reset();</pre>
					</div>
				</li>	
				<li>Library-agnostic method to get a selector from the given selector specification.  This function is used mostly by the jsPlumb demos, to cut down on repeating code across the different libraries.  But perhaps you are writing something with jsPlumb that you also wisht to be library agnostic - this function can help you. The returned object, in each of jQuery, MooTools and YUI, has a ".each" iterator.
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