There are current two events for KubeVS
 - [ShipLoadEvent](https://github.com/TechTastic/kubevs/wiki/Events#shiploadevent)
 - [ApplyForcesEvent](https://github.com/TechTastic/kubevs/wiki/Events#applyforcesevent)
 - - -
# ShipLoadEvent
This event goes in the `server_scripts` folder.

VS2 implements physics objects called Ships which are projection of blocks in the Shipyard. Whenever a Ship is loaded, this event is fired. It is only fired on the server.

## Methods
### getShipObjectServer()
Returns the ShipObjectServer of the loaded ship

## Example
Code:
```javascript
onEvent('vs.loadShip', event => {
	var ship = event.getShipObjectServer()
	console.log("Ship Name: " + ship.getSlug())
})
```

# ApplyForcesEvent
This event goes in the `server_scripts` folder.

VS2 implements an attachment system to attach Classes to Ship. This event is fired from one such attachment specifically made to fire this event. Whenever the physics thread ticks (3 times per gametick), this event is fired. It is only fired on the server.

#### _Note: This is fired from a separate thread from the gametick, so do NOT call gametick methods (ex. level.getBlockEntity(...)) within this event!_

## Methods
### getPhysShip()
Returns a PhysShipImpl which you can then use to apply forces using its methods

## Example
Code:
```javascript
onEvent('vs.applyForces', event => {
	//This event is fired every physics tick!
	//It also fires on every ship loaded after this mod was added, so filter by ship IDs!
	//Keep rhese in mind as you used this event!
	
	var physShip = event.getPhysShip()
	physShip.applyInvariantForce(Vector3d(10.0 * physShip.getInertia().getShipMass(), 0.0, 0.0))
})
```
Video: https://youtu.be/179vbGM7RnA