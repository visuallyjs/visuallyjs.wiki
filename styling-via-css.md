### Styling via CSS

In an ideal world, you'd be able to control the appearance of your UI using CSS only, but due to difference between renderers, this is not the case.  The Canvas renderer, for instance, is completely unaware of CSS, and VML can only be styled up to a point with CSS.  SVG behaves best, and perhaps at some stage in the future when all browsers in popular usage support SVG decently, we'll be able to switch over completely to CSS.

For now, though, you can - and should - still use CSS for one important consideration: z-indices.  Every Connection, Endpoint and Overlay in jsPlumb adds some element to the UI, and you should take care to establish appropriate z-indices for each of these, in conjunction with the nodes in your application. 

By default, jsPlumb adds a specific class to each of the three types of elements it creates (These class names are exposed on the jsPlumb object and can be overridden if you need to do so - see the third column in the table) 

			<table width="90%" class="table" style="align:left;font-size:12px;">
				<tr><th>Component</th><th>CSS Class</th><th>jsPlumb Member</th></tr>
				<tr><td>Connector</td><td>_jsPlumb_connector</td><td>connectorClass</td></tr>
				<tr><td>Endpoint</td><td>_jsPlumb_endpoint</td><td>endpointClass</td></tr>
				<tr><td>Overlay</td><td>_jsPlumb_overlay</td><td>overlayClass</td></tr>
			</table>

In addition to these defaults, each of the main methods you use to configure Endpoints or make Connections in jsPlumb support the following two parameters:
- **cssClass** - class(es) to set on the display elements
- **hoverClass** - class(es) to set on the display elements when in hover mode

In addition, addEndpoint and makeSource allow you to specify what these classes will be for any Connections that are dragged from them:

- **connectorClass** - class(es) to set on the display elements of Connections
- **connectorHoverClass** - class(es) to set on the display elements of Connections when in hover mode

These parameters should be supplied as a String; they will be appended as-is to the class member, so feel free to include multiple classes.  jsPlumb won't even know.