## Changes since 1.4.0

  1. [Backwards Compatibility](#backwards)
  - [New Functionality](#new)
  - [Issues Fixed](#issues)
  - [Miscellaneous](#misc)

<a name="backwards"></a>
### Backwards Compatibility
	   
- Flowchart connectors reduce the `stub` parameter automatically when the two elements are closer than the sum of the two stubs. This can be overridden by setting the `alwaysRespectStubs` parameter to true on the Flowchart connector definition.

<a name="new"></a>
### New Functionality
  	     
- Flowchart connectors reduce the `stub` parameter automatically when the two elements are closer than the sum of the two stubs. This can be overridden by setting the `alwaysRespectStubs` parameter to true on the Flowchart connector definition.
 
<a name="issues"></a>
### Issues Fixed

  - **23** - arrow overlay on Bezier connector placed incorrectly
  - **30** - Error after removing endpoint from deleted element
  - **31** - Repaint everything needs to be called twice with 1.4.0
  - **33** - allow lineWidth/outlineWidth to be specified as strings
  - **42** - error in isObject method in IE8 causes registered connection types to fail in an obscure way.
  - **43** - connections flickering with continuous anchors
  - **45** - passing empty array to addEndpoint fails

<a name="misc"></a>
### Miscellaneous

Nothing to report.
