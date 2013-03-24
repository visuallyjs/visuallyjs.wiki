### Connectors
Connectors are the lines that actually join elements of the UI.  jsPlumb has four connector implementations - a straight line, a Bezier curve, "flowchart", and "state machine".  The default connector is the Bezier curve.

You optionally specify a Connector by setting the `connector` property on a call to `jsPlumb.connect`, `jsPlumb.addEndpoint(s)`, `jsPlumb.makeSource` or `jsPlumb.makeTarget`. If you do not supply a value for `connector`, the default will be used.

You specify Connectors using the syntax described in [Connector, Endpoint, Anchor &amp; Overlay Definitions]. Allowed constructor values for each Connector type are described below:		

- **Bezier Connector**
The Bezier Connector provides a cubic Bezier path between the two Endpoints. It supports a single constructor argument:
- curviness - Optional; defaults to 150. This defines the distance in pixels that
			the Bezier's control points are situated from the anchor points.  This does not mean that your
			connector will pass through a point at this distance from your curve.  It is a hint to how you want the
			curve to travel. Rather than discuss Bezier curves at length here, we 
			refer you to <a href="http://en.wikipedia.org/wiki/B%C3%A9zier_curve" target="_blank">Wikipedia.</a>
			</p>
			<h4><a id="straightConnector">Straight Connector</a></h4>
			<p>The Straight Connector draws a straight line between the two endpoints. No constructor arguments are supported; use the <strong>endpointStyle</strong> and/or <strong>cssClass</strong>/<strong>connectorClass</strong> to a <strong>connect</strong>, <strong>addEndpoint</strong>, <strong>makeSource</strong> or <strong>makeTarget</strong> call to control the appearance of one of these Connectors.  
			</p>
			<h4><a id="flowchartConnector">Flowchart Connector</a></h4>
			<p>This type of Connector draws a connection that consists of a series of vertical or horizontal segments - the classic flowchart look. Two constructor arguments are supported:</p>
			<strong>stub</strong> - this is the minimum length, in pixels, of the initial stub that emanates from an Endpoint.  This is an optional parameter, and can be either an integer, which specifies the stub fo each end of the connector, or an array of two integers, specifying the stub for the [source, target] endpoints in the connection.  This parameter is optional, and defaults to an integer with value 30 pixels.<br/>
			<strong>gap</strong> - optional, defaults to 0 pixels. Lets you specify a gap between the end of the connector and the elements to which it is attached.
			<strong>midpoint</strong> - optional, defaults to 0.5. This is the distance between the two elements that the longest section of the flowchart connector will be drawn at.  This parameter is useful for those cases where you have programmatic control of the drawing and perhaps want to avoid some other element on the page.
			<p>This Connector supports Connections that start and end on the same element.</p>
			<h4><a id="stateMachineConnector">State Machine Connector</a></h4>
			<p>This Connector draws slightly curved lines (they are actually quadratic Bezier curves), similar to the State Machine connectors you may have seen in software like GraphViz.  Connections in which some element is both the source and the target (so-called 'loopback') are supported by these Connectors (as they are with Flowchart Connectors); in this case you get a circle. Supported parameters are:
			</p>
			<p>
			<strong>margin</strong> - Optional; defaults to 5.  Defines the distance from the element that the connector begins/ends.
			</p>
			<p>
			<strong>curviness</strong> - Optional, defaults to 10.  This has a similar effect to the curviness parameter on Bezier curves.
			</p>
			<p>
			<strong>proximityLimit</strong> - Optional, defaults to 80.  The minimum distance between the two ends of the Connector before it paints itself as 
			a straight line rather than a quadratic Bezier curve.
			</p>    
			
		</div>