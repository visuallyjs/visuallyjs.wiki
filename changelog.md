## Changes since 1.3.16

### BACKWARDS COMPATIBILITY
	   
		- Flowchart connectors do not support minStubLength anymore. Use 'stub'.
		- Perimeter anchor names now have a capitalised first letter. 'circle' is now 'Circle', for instance. This brings their naming convention
		  into line with the various other names used throughout jsPlumb.
        - jsPlumb.Defaults.ConnectorZIndex was removed.  Use CSS classes for z index.
        - Connection.setZIndex was removed.  Use CSS classes for z index.      
        - removeConnection method removed from Endpoint. use 'detach' instead.
        - Connection does not expose 'connector' anymore. Use Connection.getConnector()
        - Connection does not expose 'canvas' anymore. Use Connection.getConnector().canvas
        - support for tooltip has been removed. 
        - 'toggle' method on jsPlumb removed. use 'toggleVisible'