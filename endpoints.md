## Endpoints

An `Endpoint` models the appearance and behaviour of one end of a `Connection`; it delegates its location to an underlying `Anchor`. There are several different Endpoint types available in jsPlumb, and you can configure an Endpoint to support dragging/dropping of Connections.

### Creating an Endpoint

Endpoints are created in a number of different ways:

- when you call `jsPlumb.connect(..)` and pass an element id or DOM element as source/target, a new Endpoint is created and assigned.
- when you call `jsPlumb.addEndpoint(...)` a new Endpoint is created (and returned from the call)
- when you have configured an element using `jsPlumb.makeSource(...)` and subsequently drag a connection from that element, a new Endpoint is created and assigned.

In each of these different cases, the parameters you can use to specify the Endpoint you wish to have created are exactly the same.

### Specifying Endpoint parameters

### Endpoint types

#### Dot

#### Rectangle

#### Image

#### Blank