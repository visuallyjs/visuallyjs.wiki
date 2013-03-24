### Defaults

The easiest way to set a look and feel for your plumbing is to override the defaults that jsPlumb uses. If you do not do this you are forced to provide your overridden values on every call.  Every argument to the connect and addEndpoint methods has an associated default value in jsPlumb.

The defaults that ship with jsPlumb are stored in <em>jsPlumb.Defaults</em>, which is a Javascript object.  Valid entries, and their initial values, are:
<pre>
Anchor : "BottomCenter",
Anchors : [ null, null ],
Connector : "Bezier",
ConnectionOverlays : [ ],
DragOptions : { },
DropOptions : { },
Endpoint : "Dot",
EndpointOverlays : [ ],
Endpoints : [ null, null ],
EndpointStyle : { fillStyle : null },
EndpointStyles : [ null, null ],
EndpointHoverStyle : null,
EndpointHoverStyles : [ null, null ],
HoverPaintStyle : null,
LabelStyle : { color : "black" },
LogEnabled : false,
Overlays : [ ],
MaxConnections : 1,
PaintStyle : { lineWidth : 8, strokeStyle : "#456" },
RenderMode : "svg",
Scope : "_jsPlumb_DefaultScope"
</pre>

Note that in EndpointStyle, the default fillStyle is 'null'.  This instructs jsPlumb to use the `strokeStyle` from the attached connector to fill the endpoint.

Note also that you can specify either or both (or neither) of `EndpointStyle` and `EndpointStyles`.  This allows you to specify a different
end point for each end of a connection.  `Endpoint` and `Endpoints` use the same concept.  jsPlumb will look first in the
individual endpoint/endpoint style arrays, and then fall back to the single default version.

You can override these defaults by including this in a script somewhere:
<pre>
jsPlumb.Defaults.PaintStyle = {
	lineWidth:13,
	strokeStyle: 'rgba(200,0,0,0.5)'
}

jsPlumb.Defaults.DragOptions = { cursor: "crosshair" };

jsPlumb.Default.Endpoints = [ [ "Dot", 7 ], [ "Dot", 11 ] ];

jsPlumb.Defaults.EndpointStyles = [{ fillStyle:"#225588" }, { fillStyle:"#558822" }];
</pre>

...after the jsPlumb script has been loaded of course!  Here we have specified the following default behaviour:

- connectors are 13 pixels wide and painted with a semi-transparent red line
- when dragging an element the crosshair cursor is used
- the source endpoint is a dot of radius 7; the target endpoint is a dot of radius 11
- the source endpoint is blue; the target endpoint is green

#### jsPlumb.importDefaults
There is a helper method called **importDefaults** that allows you to import a set of values with just one call to jsPlumb.  Here's the previous example using importDefaults:
<pre>
jsPlumb.importDefaults({
	PaintStyle : {
		lineWidth:13,
		strokeStyle: 'rgba(200,0,0,100)'
	},
	DragOptions : { cursor: "crosshair" },
	Endpoints : [ [ "Dot", 7 ], [ "Dot", 11 ] ],
	EndpointStyles : [{ fillStyle:"#225588" }, { fillStyle:"#558822" }]
});
</pre>

#### Providing defaults to jsPlumb.getInstance

When you create a new instance of jsPlumb via `jsPlumb.getInstance` you can provide defaults for that instance as a constructor parameter - here's how we'd create a new instance using the same default values as the example above:

<pre>
jsPlumb.importDefaults({
	PaintStyle : {
		lineWidth:13,
		strokeStyle: 'rgba(200,0,0,100)'
	},
	DragOptions : { cursor: "crosshair" },
	Endpoints : [ [ "Dot", 7 ], [ "Dot", 11 ] ],
	EndpointStyles : [{ fillStyle:"#225588" }, { fillStyle:"#558822" }]
});
</pre>