<div class="section">
			<h3><a id="events">Events</a></h3>
			jsPlumb supports binding to several different events on Connections, Endpoints and Overlays, and also on the jsPlumb object itself.  
			
			<h4><a id="jsPlumbEvents">jsPlumb Events</a></h4>
			<p>To bind an event to jsPlumb itself, use <strong>jsPlumb.bind(event, callback)</strong>:</p>
			<div class="code">
<pre>
jsPlumb.bind("jsPlumbConnection", function(info) {
   .. update your model in here, maybe.
});
</pre>
</div>
<p>These are the events you can bind to on the jsPlumb class:</p>
			<ul>
				<li class="bullet"><strong>jsPlumbConnection</strong> - notification a Connection was established.
					<p>
						The first argument to the callback is an object with the following properties:					
					</p>
					<div class="code">
<pre>
{
  connection 		: 	the new Connection.  you can register listeners on this etc.
  sourceId 		:	id of the source element in the Connection
  targetId		:	id of the target element in the Connection
  source		:	the source element in the Connection
  target		:	the target element in the Connection
  sourceEndpoint	:	the source Endpoint in the Connection
  targetEndpoint	:	the targetEndpoint in the Connection
}
</pre>
					</div>
The second argument is the original mouse event that caused the Connection, if any.

					<p>
All of the source/target properties are actually available inside the Connection object, but - for one of those rubbish historical reasons - are provided separately because of a vagary of the <em>jsPlumbConnectionDetached</em> callback, which is discussed below.
</p>
				</li>
				<li class="bullet"><strong>jsPlumbConnectionDetached</strong> - notification a Connection was detached.  
					<p>
						As with <em>jsPlumbConnection</em>, the first argument to the callback is an object with the following properties:					
					</p>
					<div class="code">
<pre>
{
  connection		: 	the Connection that was detached.  
  sourceId		:	id of the source element in the Connection <em>before it was detached</em>
  targetId		:	id of the target element in the Connection before it was detached
  source		:	the source element in the Connection before it was detached
  target		:	the target element in the Connection before it was detached
  sourceEndpoint	:	the source Endpoint in the Connection before it was detached
  targetEndpoint	:	the targetEndpoint in the Connection before it was detached
}
</pre>

					</div>	
The second argument is the original mouse event that caused the disconnection, if any. 					
								
					<p>
As mentioned above, the source/target properties are provided separately from the Connection, because this event is fired whenever
a Connection is either detached and abandoned, or detached from some Endpoint and attached to another.  In the latter case, the
Connection that is passed to this callback is in an indeterminate state (that is, the Endpoints are still in the state they are
in when dragging, and do not reflect static reality), and so the source/target properties give you the real story.
</p>
<p> Like I said above, this is really just for rubbish historical reasons.  I'm attempting to document my way out of it!</p>
				
				</li>

				<li class="bullet"><strong>connectionDrag</strong> - notification an existing Connection is being dragged. The callback is passed the Connection.
				</li> 

				<li class="bullet"><strong>connectionDragStop</strong> - notification a Connection drag has stopped. This is only fired for existing Connections. The callback is passed the Connection that was just dragged.
				</li> 

				<li class="bullet"><strong>click</strong> - notification a Connection was clicked.  The callback is passed the Connection and the original mouse event.</li>
				<li class="bullet"><strong>dblclick</strong> - notification a Connection was double-clicked.  The callback is passed the Connection and the original mouse event.</li>
				<li class="bullet"><strong>endpointClick</strong> - notification an Endpoint was clicked.  The callback is passed the Endpoint and the original mouse event.</li>
				<li class="bullet"><strong>endpointDblClick</strong> - notification an Endpoint was double-clicked.  The callback is passed the Endpoint and the original mouse event.</li>
				<li class="bullet"><strong>contextmenu</strong> - a right-click on some given component.  jsPlumb will report right clicks on both Connections and Endpoints; the callback is passed the component that received the right-click.				
				<li class="bullet"><strong>beforeDrop</strong>
					This event is fired when a new or existing connection has been dropped. Your callback is passed a JS object with these fields:
					<ul>
						<li><strong>sourceId</strong> - the id of the source element in the connection</li>
						<li><strong>targetId</strong> - the id of the target element in the connection</li>
						<li><strong>scope</strong> - the scope of the connection</li>
						<li><strong>connection</strong> - the actual Connection object.  You can access the 'endpoints' array in a Connection to get the Endpoints involved in the Connection, but be aware that when a Connection is being dragged, one of these Endpoints will always be a transient Endpoint that exists only for the life of the drag. To get the Endpoint on which the Connection is being dropped, use the 'dropEndpoint' member.</li>
						<li><strong>dropEndpoint</strong> - this is the actual Endpoint on which the Connection is being dropped.  This <strong>may be null</strong>, because it will not be set if the Connection is being dropped on an element on which makeTarget has been called. </li>
					</ul>

					If you return false (or nothing) from this callback, the new Connection is aborted and removed from the UI.
				</li>					
				<!--li class="bullet"><strong>beforeDrag</strong>
					This event is fired when a new connection is about to be dragged.  Your callback function
					is passed the Connection that jsPlumb has just created.  If you return false (or nothing) 
					from this callback, the new Connection is aborted.
				</li-->
				<li class="bullet"><strong>beforeDetach</strong>
					This event is fired when a Connection is about to be detached, for whatever reason. Your callback function is passed the Connection that the user has just detached. Returning false from this interceptor aborts the Connection detach.
				</li>
							
			</ul>
			<h4><a id="connectionEvents">Connection Events</a></h4>		
			<p>To bind to an event on a Connection, you also use the <strong>bind</strong> method:</p>
			<div class="code">
<pre>
var connection = jsPlumb.connect({source:"d1", target:"d2"});
connection.bind("click", function(conn) {
	console.log("you clicked on ", conn);
});
</pre>
</div>
<p>These are the Connection events to which you can bind a listener:</p>
			<ul>
				<li class="bullet"><strong>click</strong> - notification a Connection was clicked.  The callback is passed the Connection and the original mouse event.</li>
				<li class="bullet"><strong>dblclick</strong> - notification a Connection was double-clicked.  The callback is passed the Connection and the original mouse event.</li>
				<li class="bullet"><strong>contextmenu</strong> - a right-click on the Connection. The callback is passed the Connection and the original event.
				<li class="bullet"><strong>mouseenter</strong> - notification the mouse entered the Connection's path.  The callback is passed the Connection and the original mouse event.</li>
				<li class="bullet"><strong>mouseexit</strong> - notification the mouse exited the Connection's.  The callback is passed the Connection and the original mouse event.</li>
			</ul>
			<h4><a id="endpointEvents">Endpoint Events</a></h4>			
			<p>To bind to an event on a Endpoint, you again use the <strong>bind</strong> method:</p>
			<div class="code">
<pre>
var endpoint = jsPlumb.addEndpoint("d1", { someOptions } );
endpoint.bind("click", function(endpoint) {
	console.log("you clicked on ", endpoint);
});
</pre>
</div>
<p>These are the Endpoint events to which you can bind a listener:</p>
			<ul>
				<li class="bullet"><strong>click</strong> - notification an Endpoint was clicked.  The callback is passed the Endpoint and the original mouse event.</li>
				<li class="bullet"><strong>dblclick</strong> - notification an Endpoint was double-clicked.  The callback is passed the Endpoint and the original mouse event.</li>
				<li class="bullet"><strong>contextmenu</strong> - a right-click on the Endpoint. The callback is passed the Endpoint and the original event.
				<li class="bullet"><strong>mouseenter</strong> - notification the mouse entered the Endpoint.  The callback is passed the Endpoint and the original mouse event.</li>
				<li class="bullet"><strong>mouseexit</strong> - notification the mouse exited the Endpoint.  The callback is passed the Endpoint and the original mouse event.</li>
				<li class="bullet"><strong>maxConnections</strong> - notification the user tried to drop a Connection on an Endpoint that already has the maximum number of Connections.  The callback is passed as first argument an object literal containing the Endpoint, the Connection the user tried to drop, and the value of maxConnections for the Endpoint, and as second argument the original mouse event.</li>
			</ul>
			<h4><a id="overlayEvents">Overlay Events</a></h4>
			Registering event listeners on an Overlay is a slightly different procedure - you provide them as arguments to the Overlay's 
			constructor.  This is because you never actually act on an 'Overlay' object.  Here's how to register a click listener on an Overlay:
			<div class="code">
<pre>jsPlumb.connect({
  source:"el1",
  target:"el2",
  overlays:[
    [ "Label", {
      events:{
        click:function(labelOverlay, originalEvent) { 
          console.log("click on label overlay for :" + labelOverlay.component); 
        }
      }
    }],
    [ "Diamond", {
      events:{
        dblclick:function(diamondOverlay, originalEvent) { 
          console.log("double click on diamond overlay for : " + diamondOverlay.component); 
        }
      }
    }] 	
  ]
});
</pre>			
			</div>		
			<p>The related component for an Overlay is available to you as the <strong>component</strong> member of the Overlay.</p>
		Note that events registered on Diamond, Arrow or PlainArrow overlays will not fire with the Canvas renderer - they work only with the SVG and VML renderers. 


		<h4><a id="jsPlumbEvents">Unbinding Events</a></h4>
		<p>On the jsPlumb object and on Connections and Endpoints, you can use the <strong>unbind</strong> method to remove a listener.  This method either takes the name of the event to unbind:
		<div class="code">
<pre>
jsPlumb.unbind("click");
</pre>
</div>		
...or no argument, meaning unbind all events:
	<div class="code">
<pre>
var e = jsPlumb.addEndpoint("someDiv");
e.bind("click", function() { ... });
e.bind("dblclick", function() { ... });

...

e.unbind("click");
</pre>
</div>

		</div>
