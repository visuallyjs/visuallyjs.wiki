### Summary ###

jsPlumb allows you to connect elements on the screen using SVG, Canvas or VML, depending on the capabilities of the browser.

It can be used with jQuery, MooTools or YUI3 (or another library of your choice if you feel like implementing an adapter for it).

### Browser Compatibility ###
jsPlumb 1.4.0 runs on everything from IE6 up.  There are some caveats, though, because of various browser/library bugs:
                
  - jQuery 1.6.x and 1.7.x have a bug in their SVG implementation for IE9 that causes hover events to not get fired.</li>
  - Safari 5.1 has an SVG bug that prevents mouse events from being passed through the transparent area of an SVG element (Safari 6.x does not seem to have the same problem)                
  - MooTools has a bug when using SVG in Firefox 11

### Setup

#### Required Imports
##### jQuery
  - jQuery 1.3.x or higher.
  - jQuery UI 1.7.x or 1.8.x (if you wish to support drag and drop). Note that if you use
					jQuery 1.8.x you must use jQuery UI 1.8.22 or higher.			    
  
<pre>&lt;script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.8.1/jquery.min.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8.23/jquery-ui.min.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="PATH_TO/jquery.jsPlumb-1.4.0-all-min.js "&gt;&lt;/script&gt;
</pre>			
			
##### MooTools

  - MooTools Core 1.2.4 or higher. jsPlumb has been tested with 1.2.4 and 1.3.3.
  - Drag.Move from MooTools More 1.2.4.4 or higher (if you wish to support drag and drop).
				
<pre>&lt;script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/mootools/1.3.3/mootools-yui-compressed.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="PATH_TO_MOO_TOOLS_MORE_1_3_2_1"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="PATH_TO/mootools.jsPlumb-1.4.0-all-min.js "&gt;&lt;/script&gt;
</pre>
			
##### YUI3
  - YUI 3.3.x.  jsPlumb has been tested on 3.3.0 only; it is possible other 3.x.x versions will work.

<pre>&lt;script type="text/javascript" src="http://yui.yahooapis.com/3.3.0/build/simpleyui/simpleyui-min.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="PATH_TO/yui.jsPlumb-1.4.0-all-min.js "&gt;&lt;/script&gt;
</pre>

#### Initializing jsPlumb

You should not start making calls to jsPlumb until the DOM has been initialized - perhaps no surprises there.  With YUI, though, the asynchronous nature of the script loading process means that you are not guaranteed that jsPlumb is ready as soon as the DOM is.  To handle this, you should bind to the "ready" event on jsPlumb (or the instance of jsPlumb you are working with):			

<pre>jsPlumb.bind("ready", function() {
...			
// your jsPlumb related init code goes here
...
});</pre>
	
There's a helper method that can save you a few precious characters:
<pre>jsPlumb.ready(function() {
...			
// your jsPlumb related init code goes here
...
});
</pre>
		
For jQuery and MooTools you do not actually need to do this; by the time the DOM ready event is fired in each of those libraries you can be sure all the JS we need has been loaded.  But in terms of explicitly calling out that you are waiting for jsPlumb, it seems like a good practice to bind to the "ready" event.

If you bind to the "ready" event after jsPlumb has already been initialized, your callback will be executed immediately.

#### Multiple jsPlumb instances
jsPlumb is registered on the browser's Window by default, providing one static instance for the whole page to use.  Should you need to, though, you can instantiate independent instances of jsPlumb, using the **getInstance** method, for example:
<pre>
var firstInstance = jsPlumb.getInstance();
</pre>
The variable 'firstInstance' can now be treated exactly as you would treat the 'jsPlumb' variable - you can set defaults, call the connect method, whatever:
<pre>
firstInstance.importDefaults({
  Connector : [ "Bezier", { curviness: 150 } ],
  Anchors : [ "TopCenter", "BottomCenter" ]
});

firstInstance.connect({source:"element1", target:"element2", scope:"someScope" });
</pre>

**getInstance** optionally takes an object that provides the defaults:
<pre>
var secondInstance = jsPlumb.getInstance({
  PaintStyle:{ 
    lineWidth:6, 
    strokeStyle:"#567567", 
    outlineColor:"black", 
    outlineWidth:1 
  },
  Connector:[ "Bezier", { curviness: 30 } ],
  Endpoint:[ "Dot", { radius:5 } ],
  EndpointStyle : { fillStyle: "#567567"  },
  Anchor : [ 0.5, 0.5, 1, 1 ]
});

secondInstance.connect({ source:"element4", target:"element3", scope:"someScope" });
</pre>

#### Z-index Considerations
You need to pay attention to the z-indices of the various parts of your UI when using jsPlumb, in particular to ensure that the elements that jsPlumb adds to the DOM do not overlay other parts of the interface. 

jsPlumb adds an element to the DOM for each Endpoint, Connector and Overlay. So for a connection having visible Endpoints at each end and a label in the middle, jsPlumb adds four elements to the DOM.  The actual elements it adds depend on the renderer in use (Canvas/SVG/VML).			

To help you organise z-indices correctly, jsPlumb adds a CSS class to each type of element it adds. They are as follows:			
		<table style="color:black;font-size:90%;">
			<tr><td><strong>Component</strong></td><td><strong>Class</strong></td></tr>
			<tr><td>Endpoint</td><td>_jsPlumb_endpoint</td></tr>
			<tr><td>Connector</td><td>_jsPlumb_connector</td></tr>
			<tr><td>Overlay</td><td>_jsPlumb_overlay</td></tr>
		</table>            
                            
In addition, whenever the mouse is hovering over an Endpoint or Connection, that component is assigned the class **_jsPlumb_hover**.                


