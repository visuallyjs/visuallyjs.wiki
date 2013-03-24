### Basic Concepts
	
jsPlumb is all about connecting things together, so the core abstraction in jsPlumb is the <strong>Connection</strong> object, which is itself broken down into these four concepts:
			
- **Anchor** - a location, relative to an element's origin, at which an Endpoint can exist. You do not create these yourself; you supply hints to the various jsPlumb functions, which create them as needed.  They have no visual representation; they are a logical position only. Anchors can be referenced by name, for the Anchors that jsPlumb ships with, or a four element array describing `[ x, y, x orientation, y orientation ]`.

See the [Anchors](anchors) page for more detail.
				
- **Endpoint** - the visual representation of one end of a Connection.  You can create and attach these to elements yourself, which you are required to do to support drag and drop, or have jsPlumb create them when creating a Connection programmatically using `jsPlumb.connect(...)`.  You can also join two Endpoints programmatically, by passing them as arguments to `jsPlumb.connect(...)`.

See the [Endpoints](endpoints) page for more detail.

- **Connector** - the visual representation of the line connecting two elements in the page.  jsPlumb has four types of these available as defaults - a Bezier curve, a straight line, 'flowchart' connectors and 'state machine' connectors. You do not interact with Connectors; you just specify definitions of them when you need to - see <a href="#definitions">Connector, Endpoint &amp; Overlay Definitions</a> <br/><br/></li>
                                                                                                                                                                                                                                                                                                                                         See the [Connectors](connectors) page for more detail.
                                                                                                                                                                                                                                                                                                                                  
				
- **Overlay** - a UI component that is used to decorate a Connector, such as a Label, Arrow, etc.


One Connection is made up of two Endpoints, a Connector, and zero or more Overlays working together to join two elements.

jsPlumb's public API exposes only Connection and Endpoint, handling the creation and configuration of everything else internally. But you still need to be across the concepts encapsulated by Anchor, Connector and Overlay.