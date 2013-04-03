<a id="dragAndDropExamples"><h3>Draggable Connections Examples</h3></a>
			This is a list of examples of how to use jsPlumb to create Connections using drag and drop.
			<p>
			The basic procedure is:
			<ol>
				<li>1a. Create Endpoints and register them on elements in your UI</li>
				<li>1b. alternatively, create a source endpoint and then make some element a drop target </li>
				<li>2. Drag and Drop</li>
			</ol>
			That's all there is to it.  Of course there are plenty of options you can set when doing this...it will be easier
			to show you some examples:
			</p>
			<ul>
				<li>Define an Endpoint with default appearance, that is both a source and target of new Connections:
<div class="code">
<pre>var endpointOptions = { isSource:true, isTarget:true }; 
</pre>
</div>				 				
				</li>
				
				<li>Register that Endpoint on window3, specifying that it should be located in the top center of the element:
<div class="code">
<pre>var window3Endpoint = jsPlumb.addEndpoint('window3', { anchor:"TopCenter" }, endpointOptions );  
</pre>
</div>
Notice here the usage of the three-argument addEndpoint  - we can reuse 'endpointOptions' with a different Anchor for another element.  This is a useful
practice to get into.<br/><br/>
				</li>
				
				<li>Now register that Endpoint on window4, specifying that it should be located in the bottom center of the element:
<div class="code">
<pre>var window4Endpoint = jsPlumb.addEndpoint('window4', { anchor:"BottomCenter" }, endpointOptions );  
</pre>
</div>
Now we have two Endpoints, both of which support drag and drop of new Connections.  We can use these to make a programmatic Connection, too, though:<br/><br/>
				</li>				
				
				<li>Connect window3 to window4 with a 25px wide yellow Bezier that has a 'curviness' of 175:
<div class="code">
<pre>jsPlumb.connect({ 
	source:window3Endpoint,
	target:window4Endpoint,
	connector: [ "Bezier", 175 ],
	paintStyle:{ lineWidth:25, strokeStyle:'yellow' }
});  
</pre>
</div>
				</li>
				
				<li>Define an Endpoint that creates Connections that are 20px wide straight lines, that is both a source and target of new Connections,
				and that has a 'scope' of 'blueline'. Also, this Endpoint mandates that once it is full, Connections can
				no longer be dragged from it (even if 'reattach' is specified on a Connection):
<div class="code">
<pre>var endpointOptions = { 
	isSource:true, 
	isTarget:true,
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dragAllowedWhenFull:false	 
}; 
</pre>
</div>				 				
				</li>
				
				<li>Define an Endpoint that will be anchored to "TopCenter".  It creates Connections that are 20px wide straight lines, that is both a source and target of new Connections,
				and that has a 'scope' of 'blueline'. Also, this Endpoint mandates that once it is full, Connections can
				no longer be dragged from it (even if 'reattach' is specified on a Connection):
<div class="code">
<pre>var endpointOptions = {
	anchor:"TopCenter", 
	isSource:true, 
	isTarget:true,
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dragAllowedWhenFull:false	 
}; 
</pre>
</div>				 				
				</li>
				
				<li>Define an Endpoint that will create a dynamic anchor which can be positioned at "TopCenter" or "BottomCenter".  It creates Connections that are 20px wide straight lines, it is both a source and target of new Connections,
				and it has a 'scope' of 'blueline'. Also, this Endpoint mandates that once it is full, Connections can
				no longer be dragged from it (even if 'reattach' is specified on a Connection):
<div class="code">
<pre>var endpointOptions = {
	anchor:[ "TopCenter", "BottomCenter" ], 
	isSource:true, 
	isTarget:true,
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dragAllowedWhenFull:false	 
}; 
</pre>
</div>				 				
				</li>
				
				<li>Exactly the same as before, but shows how you can use "anchors" instead of "anchor", if that makes you feel happier:
<div class="code">
<pre>var endpointOptions = {
	anchors:[ "TopCenter", "BottomCenter" ], 
	isSource:true, 
	isTarget:true,
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dragAllowedWhenFull:false	 
}; 
</pre>
</div>				 				
				</li>								
				
<li>Define an Endpoint that is a 30px blue dot, creates Connections that are 20px wide straight lines, is both a source and target of new Connections,
				has a 'scope' of 'blueline', and has an event handler that pops up an alert (note: the event handler name means this example is jQuery - MooTools
				and YUI3 use different event handler names):
<div class="code">
<pre>var endpointOptions = { 
	isSource:true, 
	isTarget:true,
	endpoint: [ "Dot", { radius:30 } ],
	style:{fillStyle:'blue'},
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dropOptions:{ drop:function(e, ui) { alert('drop!'); } }	 
}; 
</pre>
</div>				 				
				</li>
				
			<li>Same example as before, but this is for MooTools, and the Endpoint can support up to 5 connections (the default is 1):
<div class="code">
<pre>var endpointOptions = { 
	isSource:true, 
	isTarget:true,
	endpoint: [ "Dot", { radius:30 } ],
	style:{ fillStyle:'blue' },
	maxConnections:5,
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dropOptions:{ onDrop:function(e, ui) { alert('drop!'); } }	 
}; 
</pre>
</div>				 				
				</li>
				
				<li>Same example again, but maxConnections being set to -1 means that the Endpoint has no maximum limit of Connections:
<div class="code">
<pre>var endpointOptions = { 
	isSource:true, 
	isTarget:true,
	endpoint: [ "Dot", {radius:30} ],
	style:{ fillStyle:'blue' },
	maxConnections:-1,
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dropOptions:{ onDrop:function(e, ui) { alert('drop!'); } }	 
}; 
</pre>
</div>				 				
				</li>
				
				<li>Same example again, but for YUI3.  Note the drop callback is "drop:hit":
<div class="code">
<pre>var endpointOptions = { 
	isSource:true, 
	isTarget:true,
	endpoint: [ "Dot", { radius:30 } ],
	style:{fillStyle:'blue'},
	maxConnections:-1,
	connector : "Straight",
	connectorStyle: { lineWidth:20, strokeStyle:'blue' },
	scope:"blueline",
	dropOptions:{ "drop:hit":function(e, ui) { alert('drop!'); } }	 	
}; 
</pre>
</div>				 				
				</li>				
				
	<li>Assign a UUID to the endpoint options created above, and add as Endpoints to "window1" and "window2":
<div class="code">
<pre>
jsPlumb.addEndpoint("window1", { uuid:"abcdefg" }, endpointOptions );
jsPlumb.addEndpoint("window2", { uuid:"hijklmn" }, endpointOptions );
</pre>
</div>	
	</li>
	
	<li>Connect the two Endpoints we just registered on "window1" and "window2":
<div class="code">
<pre>
jsPlumb.connect({uuids:["abcdefg", "hijklmn"]});
</pre>
</div>	
	</li>
	
	<li>Create a source Endpoint, register it on some element, then make some other element a Connection target:
<div class="code">
<pre>
var sourceEndpoint = { isSource:true, endpoint:[ "Dot", { radius:50 } ] };
var targetEndpoint = { endpoint:[ "Rectangle", { width:10, height:10 } ] };
jsPlumb.addEndpoint( "window1", sourceEndpoint );
jsPlumb.makeTarget( "window2", targetEndpoint );
</pre>
</div>	
Notice that the endpoint definition we use on the target window does not include the "isTarget:true" directive.  jsPlumb ignores that flag when
creating a connection using an element as the target; but if you then tried to drag another connection to the Endpoint that was created, you would
not be able to.  To permit that, you would set 'isTarget:true' on the targetEndpoint options defined above.
	
	</li>
				
			</ul>
		</div>