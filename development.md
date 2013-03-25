### Advanced Topics

#### Which files are which?

In development, jsPlumb is broken up into various scripts:

- jsPlumb-util-x.x.x.js
There are the jsPlumb utility functions (and some base classes).
- jsPlumb-x.x.x.js
This is the main jsPlumb engine.
- jsPlumb-defaults-x.x.x.js
This contains the default Anchor, Endpoint, Connector and Overlay implementations.
- jsPlumb-endpoint-x.x.x.js
This contains the Endpoint code
- jsPlumb-connection-x.x.x.js
This contains the Connection code
- jsPlumb-renderers-canvas-x.x.x.js
This contains the HTML5 canvas render code.
- jsPlumb-renderers-svg-x.x.x.js
This contains the SVG render code.
- jsPlumb-renderers-vml-x.x.x.js
This contains the VML render code.
- jsPlumb-connectors-statemachine-x.x.x.js
The State Machine connector.
- jsPlumb-connectors-flowchart-x.x.x.js
The Flowchart connector.
- &lt;LIBRARY_PREFIX&gt;.jsPlumb-x.x.x.js
This contains library-specific helper methods.  jsPlumb ships with three of these - one each for jQuery, MooTools and YUI3. See below for information on how to create a new library implementation.
- jsBezier-0.X-min.js
These are the Bezier curve functions; they are maintained in a separate project called [jsBezier](https://github.com/sporritt/jsBezier)

These files are packaged together to form the scripts that people use, for example:
- jquery.jsPlumb-1.4.0-all.js

Contains jsPlumb-util-1.4.0.js, jsPlumb-1.4.0.js, jsPlumb-defaults-1.4.0.js, jsPlumb-anchors-1.4.0.js, jsPlumb-endpoint-1.4.0.js, jsPlumb-connection-1.4.0.js, jsPlumb-renderers-canvas-1.4.0.js, jsPlumb-renderers-svg-1.4.0.js, jsPlumb-renderers-vml-1.4.0.js, jsPlumb-connectors-statemachine-1.4.0.js, jsPlumb-connectors-flwochart-1.4.0.js, jquery.jsPlumb-1.4.0.js and jsBezier-0.6-min.js

- jquery.jsPlumb-1.4.0-all-min.js
A minified version of the script above (minified using the YUI Compressor)

#### Pluggable Library Support
Out of the box, jsPlumb can be run on top of jQuery, MooTools or YUI3.  This is achieved by delegating several core methods - tasks such as finding an element by id, finding an element's position or dimensions, initialising a draggable, etc - to the library in question.

To develop one of these, your test page should include the first two scripts discussed above, and then your own script containing your library specific functionality.  The existing implementations may be documented well enough for you to create your own, but contact me if you need assistance.  If you do this, it would be great to share it with everyone...

To date, I've been contacted by a few different groups who have been working on an ExtJS adapter currently, but nothing seems to have yet come to fruition.