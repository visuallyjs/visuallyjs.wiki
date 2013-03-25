### Querying jsPlumb

#### Connections
There are two ways of retrieving connection information from jsPlumb. `getConnections` is the original method; this method has since been supplanted by `jsPlumb.select`, a much more versatile variant (although which, admittedly, uses getConnections internally).

- **getConnections**
Before you use this method you should understand jsPlumb's notion of 'scope' - documentation is [WHERE](scope)
			
##### Retrieving connections for a single scope
To do this, you call getConnections with either no arguments, in which case jsPlumb uses the default scope, or with a string specifying one scope
<pre>
var connectionList = jsPlumb.getConnections();     // you get a list of Connection objects that are in the default scope.
</pre>			
Compare this with:
<pre>var connectionList = jsPlumb.getConnections("myScope");     // you get a list of Connection objects that are in "myScope".
</pre>			
#####More advanced filtering
getConnections optionally takes a JS object specifying filter parameters, of which there are three:

    - **scope** - the scope(s) of the connection type(s) you wish to retrieve
    - **source** - limits the returned connections to those that have this source id
    - **target** - limits the returned connections to those that have this target id

Each of these three parameters may be supplied as a string, which for source and target is an element id and for scope is the name of the scope, or a list of strings.  Also, you can pass "*" in as the value for any of these - a wildcard, meaning any value.  See the examples below.

**Important:** The return value of a call to getConnection using a JS object as parameter varies on how many scopes you defined.  If you defined only a single scope then jsPlumb returns you a list of Connections in that scope.  Otherwise the return value is a dictionary whose keys are  scope names, and whose values are lists of Connections. For example, the following call:
<pre>
	jsPlumb.getConnections({scope:["someScope", "someCustomScope"]});
</pre>
would result in this output:			
<pre>
{
	"someScope" : [ 1..n Connections ],
	"someCustomScope": [ 1..m Connections ]
}
</pre>

This has tripped up many a developer who has been reluctant to take the time to read the documentation.  

There is an optional second parameter that tells getConnections to flatten its output and just return you an array.  The previous example with this parameter would look like this:
<pre>
	jsPlumb.getConnections({scope:["someScope", "someCustomScope"]}, true);
</pre>
...and would result in this output:			
<pre>
[ 1..n Connections ]
</pre>
The following examples show the various ways you can get connection information:

    - Get all connections:	
<pre>
var c = jsPlumb.getAllConnections();  
</pre>				
    - Get all connections for the default scope only (return value is a list):
<pre>
var c = jsPlumb.getConnections();  
</pre>
    - Get all connections for the given scope (return value is a list):	
<pre>
var c = jsPlumb.getConnections({scope:"myTestScope"});  
</pre>
    - Get all connections for the given scopes (return value is a map of scope names to connection lists):	
<pre>
var c = jsPlumb.getConnections({scope:["myTestScope", "yourTestScope"]});  
</pre>
    - Get all connections for the given source (return value is a map of scope names to connection lists):
<pre>
var c = jsPlumb.getConnections({source:"mySourceElement"});  
</pre>	
    - Get all connections for the given sources (return value is a map of scope names to connection lists):	
<pre>
var c = jsPlumb.getConnections({source:["mySourceElement", "yourSourceElement"]});  
</pre>
    - Get all connections for the given target (return value is a map of scope names to connection lists):
<pre>
var c = jsPlumb.getConnections({target:"myTargetElement"});  
</pre>
    - Get all connections for the given source and targets (return value is a map of scope names to connection lists):
<pre>
var c = jsPlumb.getConnections({source:"mySourceElement", target:["target1", "target2"]});  
</pre>		
    - Get all connections for the given scope, with the given source and target (return value is a list of connections):
<pre>
var c = jsPlumb.getConnections({scope:'myScope", source:"mySourceElement", target:"myTargetElement"});  
</pre>

- **jsPlumb.select**
`jsPlumb.select` provides a fluid interface for working with lists of Connections.  The syntax used to specify which Connections you want is identical to that which you use for getConnections, but the return value is an object that supports most operations that you can perform on a Connection, and which is also chainable, for setter methods. Certain getter methods are also supported, but these are not chainable; they return an array consisting of all the Connections in the selection along with the return value for that Connection.

This is the full list of setter operations supported by jsPlumb.select:

    - addClass
    - removeClass
    - addOverlay
    - removeOverlay
    - removeOverlays
    - showOverlay
    - hideOverlay
    - showOverlays
    - hideOverlays
    - removeAllOverlays
    - setLabel
    - setPaintStyle
    - setHoverPaintStyle
    - setDetachable
    - setReattach
    - setConnector
    - setParameter
    - setParameters
    - detach
    - repaint
    - setType
    - addType
    - removeType
    - toggleType
    - setVisible

Each of these operations returns a selector that can be chained.

These is the full list of getter operations supported by jsPlumb.select:
    - getLabel
    - getOverlay
    - isHover
    - isVisible
    - isDetachable
    - isReattach
    - getParameter
    - getParameters
    - getType
    - hasType

Each of these operations returns an array whose entries are [ value, Connection ] arrays, where 'value' is the return value from the given Connection.  Remember that the return values from a getter are not chainable, but a getter may be called at the end of a chain of setters.

Some examples:
			
    - Select all Connections and set their hover state to be false:
<pre>
jsPlumb.select().setHover(false);
</pre>
</div>
			Select all Connections from "d1" and remove all Overlays:

<div class="code">
<pre>
jsPlumb.select({source:"d1"}).removeAllOverlays();
</pre>
</div>

Select all connections in scope "foo" and set their paint style to be a thick blue line:
<div class="code">
<pre>
jsPlumb.select({scope:"foo"}).setPaintStyle({ strokeStyle:"blue", lineWidth:5 });
</pre>
</div>
Select all Connections from "d1" and detach them:
<div class="code">
<pre>
jsPlumb.select({source:"d1"}).detach();
</pre>
</div>
            
			Select all Connections and add the classes "foo" and "bar" to them :

<div class="code">
<pre>
jsPlumb.select().addClass("foo bar");
</pre>
</div>            
            
			Select all Connections and remove the class "foo" from them :

<div class="code">
<pre>
jsPlumb.select().removeClass("foo");
</pre>
</div>                                    
            
<h5>.each iterator</h5>
The return value of jsPlumb.select has a <strong>.each</strong> function that allows you to iterate through the list, performing an operation on each one:
<div class="code">
<pre>
jsPlumb.select({scope:"foo"}).each(function(connection) {
	
		// do something 
});
</pre>
</div>
.each is itself chainable:
<div class="code">
<pre>
jsPlumb.select({scope:"foo"}).each(function(connection) {
	
		// do something 

}).setHover(true);
</pre>
</div>


<h5>Other properties/functions</h5>
<ul>
	<li class="bullet"><strong>length</strong> - this member reports the number of Connections in the selection</li>
	<li class="bullet"><strong>get(idx)</strong> - this function allows you to retrieve a Connection from the selection</li>
</ul>


		
		<div class="section">
			<h3><a id="selectEndpoints">Selecting Endpoints</a></h3>
			<strong>jsPlumb.selectEndpoints</strong> provides a fluid interface for working with lists of Endpoints.
			The syntax used to specify which Endpoints you want is identical to that which you use for jsPlumb.select,
			and the return value is an object that supports most operations that you can perform on an Endpoint (and
			which is also chainable, for setter methods). Certain getter methods are also supported, but these are not
			chainable; they return an array consisting of all the Endpoints in the selection along with the return
			value for that Endpoint.
			<p>
				Four parameters are supported by selectEndpoints - each of these except 'scope' can be provided as either
				a string, a selector, a DOM element, or an array of a mixture of these types.  'scope' can be provided as either
				a string or an array of strings:
            </p>
            <ul>
                <li class="bullet">element - element(s) to get both source and target endpoints from</li>
                <li class="bullet">source - element(s) to get source endpoints from</li>
                <li class="bullet">target - element(s) to get target endpoints from</li>
                <li class="bullet">scope - scope(s) for endpoints to retrieve.</li>					
            </ul>
			This is the full list of setter operations supported by jsPlumb.selectEndpoints:
			<ul>
                <li class="bullet">addClass</li>
                <li class="bullet">removeClass</li>                                
				<li class="bullet">addOverlay</li>
				<li class="bullet">removeOverlay</li>
				<li class="bullet">removeOverlays</li>
				<li class="bullet">showOverlay</li>
				<li class="bullet">hideOverlay</li>
				<li class="bullet">showOverlays</li>
				<li class="bullet">hideOverlays</li>
				<li class="bullet">removeAllOverlays</li>
				<li class="bullet">setLabel</li>
				<li class="bullet">setPaintStyle</li>
				<li class="bullet">setHoverPaintStyle</li>				
				<li class="bullet">setConnector</li>
				<li class="bullet">setParameter</li>
				<li class="bullet">setParameters</li>
				<li class="bullet">repaint</li>
				<li class="bullet">setType</li>
				<li class="bullet">addType</li>
				<li class="bullet">removeType</li>
				<li class="bullet">toggleType</li>
				<li class="bullet">setVisible</li>				
			</ul>

			Each of these operations returns a selector that can be chained.
            <p>
			This is the full list of getter operations supported by jsPlumb.select:                
            </p>
            <ul>
                <li class="bullet">getLabel</li>
                <li class="bullet">getOverlay</li>
                <li class="bullet">isHover</li>				
                <li class="bullet">isVisible</li>					
                <li class="bullet">getParameter</li>
                <li class="bullet">getParameters</li>
                <li class="bullet">getType</li>
                <li class="bullet">hasType</li>
            </ul>

            <p>                
			Each of these operations returns an array whose entries are [ value, Endpoint ] arrays, where 'value'
			is the return value from the given Endpoint. Remember that the return values from a getter are not chainable,
			but a getter may be called at the end of a chain of setters.
			</p>
            Other methods (not chainable):
            <ul>
                <li class="bullet">delete - deletes the Endpoints in the selection</li>
                <li class="bullet">detachAll - detaches all Connections from the Endpoints in the selection </li>
            </ul>

			<p>Some examples:</p>
			Select all Endpoints and set their hover state to be false:

<div class="code">
<pre>
jsPlumb.selectEndpoints().setHover(false);
</pre>
</div>
			Select all source Endpoints on "d1" and remove all Overlays:

<div class="code">
<pre>
jsPlumb.selectEndpoints({source:"d1"}).removeAllOverlays();
</pre>
</div>
            
			Select all source Endpoints on "d1" and add the classes "foo" and "bar" to them :

<div class="code">
<pre>
jsPlumb.selectEndpoints({source:"d1"}).addClass("foo bar");
</pre>
</div>            
            
			Select all source Endpoints on "d1" and remove the class "foo" from them :

<div class="code">
<pre>
jsPlumb.selectEndpoints({source:"d1"}).removeClass("foo");
</pre>
</div>                        
            

Select all Endpoints in scope "foo" and set their fill style to be blue:
<div class="code">
<pre>
jsPlumb.selectEndpoints({ scope:"foo" }).setPaintStyle({ fillStyle:"blue" });
</pre>
</div>
Select all Endpoints from "d1" and detach their Connections:
<div class="code">
<pre>
jsPlumb.selectEndpoints({source:"d1"}).detachAll();
</pre>
</div>
<h5>.each iterator</h5>
The return value of jsPlumb.selectEndpoints has a <strong>.each</strong> function that allows you to iterate through the list, performing an operation on each one:
<div class="code">
<pre>
jsPlumb.selectEndpoints({scope:"foo"}).each(function(endpoint) {
	
		// do something 
});
</pre>
</div>
.each is itself chainable:
<div class="code">
<pre>
jsPlumb.selectEndpoints({scope:"foo"}).each(function(endpoint) {
	
		// do something 

}).setHover(true);
</pre>
</div>


<h5>Other properties/functions</h5>
<ul>
	<li class="bullet"><strong>length</strong> - this member reports the number of Endpoints in the selection</li>
	<li class="bullet"><strong>get(idx)</strong> - this function allows you to retrieve an Endpoint from the selection</li>
</ul>