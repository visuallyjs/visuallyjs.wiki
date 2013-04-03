The speed at which jsPlumb executes, and the practical limit to the number of manageable connections, is greatly affected by the browser upon which it is being run.  At the time of writing, it will probably not surprise you to learn that it runs fastest in Chrome, followed by Safari/Firefox, and then IE browsers in descending version number order.

#### Suspending Drawing

Every `connect` or `addEndpoint` call in jsPlumb ordinarily causes a repaint of the associated element, which is kind of what you want.  But if you are performing some kind of "bulk" operation - like loading data on page load perhaps - it is recommended that you suspend drawing before doing so:
<pre>
jsPlumb.setSuspendDrawing(true);
...
 - load up all your data here -
...
jsPlumb.setSuspendDrawing(false, true);
</pre>
Notice the second argument in the last call to `setSuspendDrawing`: it instructs jsPlumb to immediately perform a full repaint (by calling, internally, `repaintEverything`).

I said above it is recommended that you do this.  It really is.  It makes an enormous difference to the load time when you're dealing with a lot of connections on slower browsers.

#### Anchor Types
`Continuous` anchors are the type that require the most maths, because they have to calculate their position every time a paint cycle occurs. `Dynamic` and `Perimeter` anchors are the next slowest.  `Static` anchors like "Top", "Bottom" etc are the fastest.