## Changes since 1.3.16

Despite the fact that 1.4.0 is a minor version upgrade, it has still turned out to be considerably larger than I had envisaged.  

  1. [Backwards Compatibility](#backwards)
  - [New Functionality](#new)
  - [Issues Fixed](#issues)
  - [Miscellaneous](#misc)

<a name="backwards"></a>
### Backwards Compatibility
	   
- Flowchart connectors do not support `minStubLength` anymore. Use `stub`.
- Perimeter anchor names now have a capitalised first letter. `circle` is now `Circle`, for instance. This brings their naming convention into line with the various other names used throughout jsPlumb.
- `jsPlumb.Defaults.ConnectorZIndex` was removed.  Use CSS classes for z index.
- `Connection.setZIndex(..)` was removed.  Use CSS classes for z index.      
- `removeConnection` method removed from Endpoint. use 'detach' instead.
- Connection does not expose `connector` anymore. Use `Connection.getConnector()`
- Connection does not expose `canvas` anymore. Use `Connection.getConnector().canvas`
- support for tooltip has been removed. 
- `toggle(..)` method on jsPlumb removed. use `toggleVisible(..)`
- - `delete` method on `jsPlumb.selectEndpoints(..)` return type renamed to `remove` (IE parsing issue)

<a name="new"></a>
### New Functionality
  	        
- jsPlumb now registers as an AMD module if an AMD loader is found in the page.  Two registrations are made:`jsplumb` for the static instance, and `jsplumbinstance`, for a new instance.
		
- internally, all Connectors are now composed of a set of Segments, of which there are three types - `Bezier`, `Straight`, and `Arc`. 
		
- return value from `jsPlumb.select` and `jsPlumb.selectEndpoints` now supports the `setType` method.
		
- `setType`/`addType` functions now support parameterised types (see [this page](types))
        
- added `remove` function to jsPlumb: removes an element from the DOM and its associated Endpoints and their Connections.
        
- Flowchart Connectors now support a `cornerRadius` parameter, which allows you to specify a radius for curved corners.  default is 0.
        
- Straight Connectors now support the `stub` parameter.
        
- Added `addClass` and `removeClass` methods to Connection and Endpoint, and to the return value of `jsPlumb.select` and `jsPlumb.selectEndpoints`.
        
- Added `bind` and `unbind` to the return value of `jsPlumb.select` and `jsPlumb.selectEndpoints`.
        
- Added `hoverClass` member to jsPlumb; this is set when hovering over a Connection or Endpoint. default is **_jsPlumb_hover**.  Also set on all Overlays for a Connection or Endpoint.
        
- `jsPlumb.select` now supports a `connections` parameter, which is an existing list of Connections.  
        
- Added `setSuspendEvents(..)` to Connection, Endpoint and `jsPlumb.select`/`jsPlumb.selectEndpoints` return values.
        
- Continuous Anchors now support a `faces` constructor parameter, eg:
<pre>
anchor:["Continuous", {faces:["top", "bottom"] } ]
</pre>
There are four instances of this already prepared:
  - `ContinuousLeft`
  - `ContinuousTop`
  - `ContinuousRight`
  - `ContinuousBottom`
             

- Added `Top`, `Right`, `Bottom` and `Left` Anchor aliases for `TopCenter`, `RightMiddle`, `BottomCenter` and `LeftMiddle`
        
- Added support for containment in YUI (supply a selector as the value for a `constrain2node` or `containment` parameter to jsPlumb.draggable)

- Added `setAnchor` method to Endpoint
 
- Added `setAnchor` to chainable methods from `jsPlumb.selectEndpoints(..)` function

- `jsPlumb.connect(..)` now accepts an `events` object for registration of event handlers at Connection creation (rather than having to bind them afterwards)

- Endpoint methods like `makeTarget`, `makeSource` and `addEndpoint` now accept an `events` object for registration of event handlers.

- `makeSource` now supports "parent" as value of parent parameter. previously this had to be a selector or DOM element.

- Added `_jsPlumb_endpoint_connected` class to Endpoints that have one or more connection
        
- Added `_jsPlumb_endpoint_full` class to Endpoints that are full

- Added `_jsPlumb_dragging` class to Connections that are currently being dragged

- Added `_jsPlumb_element_dragging` to Connections (and their Endpoints) whose source or target element is being dragged

- Added `_jsPlumb_source_element_dragging` to Connections (and their Endpoints) whose source element is being dragged

- Added `_jsPlumb_target_element_dragging` to Connections (and their Endpoints) whose target element is being dragged
 
- Added `_jsPlumb_endpoint_drop_allowed` class to Endpoints when a Connection is hovering over them and a drop would be allowed.

- Added `_jsPlumb_endpoint_drop_forbidden` class to Endpoints when a Connection is hovering over them and a drop would not be allowed.

- Added `checkDropAllowed` interceptor

- Added the ability to associate a css class with an Anchor (the class is added to the anchor's endpoint and to its associated element, with a prefix. see the [Anchor documentation](anchors#css))

- Added `mousedown` and `mouseup` events to Endpoints and Connections

- jsPlumb now throws exceptions if you request an Anchor, Endpoint or Connector type that does not exist. this can be suppressed (although why you would want to do this i'm not sure) with the `DoNotThrowErrors` default setting.
 
<a name="issues"></a>
### Issues Fixed

- **262** -  retrieve path from Flowchart Connector
- **283** -   Firefox: SVG line repaint issues
- **289** - 	JS errors after dropping a target endpoint on a source
- **290** - 	setId doesn't work.
- **292** - 	fire connectionDrag event when dragging a new connection.
- **296**	-	docs refer to 'removeEveryEndpoint'; they should refer to 'deleteEveryEndpoint'
- **297** -	cannot use connection types
- **300** -   typo in unmakeSource 
- **302** -   removeAllEndpoints not functioning correctly
- **303** -   mixture of continuous and static anchors causes paint issues
- **305** -   Add pointer-events to the properties of connection
- **310** - 	Endpoint does not honor the cssClass option
- **311** -   add options to Continuous anchor
- **312** -   jsPlumb mouseenter event fails with jQuery 1.9.0 (Firefox)
- **322** -	Connector gap option for source and target
- **324** -	beforeDetach firing too many times
- **330** -	Change endpoint anchor
- **342** -	ensure endpoints are cleared from anchor lists on deleteEndpoint call

<a name="misc"></a>
### Miscellaneous
- jsPlumb overlay class and custom Overlay class are now set correctly on VML arrow Overlays

- couple of fixes for jsPlumbUtil merge function
