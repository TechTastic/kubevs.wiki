There are several sided events for KubeVS
 - [**Server Events**](https://github.com/TechTastic/kubevs/wiki/Events#server-events)
     - [ShipLoadEvent](https://github.com/TechTastic/kubevs/wiki/Events#shiploadevent)
     - [ApplyForcesEvent](https://github.com/TechTastic/kubevs/wiki/Events#applyforcesevent)
     - [ShipLoadEvent](https://github.com/TechTastic/kubevs/wiki/Events#shiptickevent)
     - [BlockStateInfoEvent](https://github.com/TechTastic/kubevs/wiki/Events#blockstateinfoevent)
 - [**Client Events**](https://github.com/TechTastic/kubevs/wiki/Events#client-events)
     - [ShipLoadClientEvent](https://github.com/TechTastic/kubevs/wiki/Events#shiploadclientevent)
     - [ShipRenderEvent](https://github.com/TechTastic/kubevs/wiki/Events#shiprenderevent)
---

# Server Events
## ShipLoadEvent
This event goes in the `server_scripts` folder.

VS2 implements physics objects called Ships which are projection of blocks in the Shipyard. Whenever a Ship is loaded, this event is fired. It is only fired on the server.

### Methods
#### getShipObjectServer()
Returns the ShipObjectServer of the loaded ship

### Example
Code:
```javascript
onEvent('vs.ship.load', event => {
	var ship = event.getShipObjectServer()
	console.log("Ship Name: " + ship.getSlug())
})
```

## ApplyForcesEvent
This event goes in the `server_scripts` folder.

VS2 implements an attachment system to attach Classes to Ships. This event is fired from any/every ship with a ShipControl attached to it. Whenever the physics thread ticks (3 times per gametick), this event is fired. It is only fired on the server.

***Note: This is fired from a separate thread from the gametick, so do NOT call gametick methods (ex. level.getBlockEntity(...)) within this event!***

### Methods
#### getPhysShip()
Returns a PhysShipImpl which you can then use to apply forces using its methods

### Example
Code:
```javascript
onEvent("vs.ship.phys_tick", event => {
	// This happens on the physics tick, dont try to edit the game tick. (i.e. level.getBlockState(pos))
	// This only applies to ship that have ShipControl attached to them.
	// To attach a ship, do ShipControl.attachToShip(serverShip) where serverShip is a ServerShip
	
	event.getPhysShip.applyInvariantForce(Vector3d(0.0, 100.0 * event.getPhysShip.inertia.shipMass, 0.0))
})
```
Video: TO REDO WITH NEW CODE

## ShipTickEvent
This event goes in the `server_scripts` folder.

VS2 implements an attachment system to attach Classes to Ships. This event is fired from any/every ship with a ShipControl attached to it. Whenever the game ticks, this event is fired. It is only fired on the server.

***Note: This is fired from a separate thread from the physics tick, so do NOT call physics tick methods (ex. physShip.applyInvariantForce(...)) within this event!***

### Methods
#### getServerShip()
Returns the ServerShip to which its attached to IF the ServerShip is not null!

### Example
Code:
```javascript
onEvent("vs.ship.game_tick", event => {
	// This happens on the game tick, so you can edit the game tick here.
	// This only applies to ship that have ShipControl attached to them.
	// To attach a ship, do ShipControl.attachToShip(serverShip) where serverShip is a ServerShip
})
```

## BlockStateInfoEvent
This event goes in the `server_scripts` folder.

VS2 implements a custom registry for `BlockStateInfoProviders` which are used to generate and cache the values of every Block via BlockState. These values include **mass** and **BlockType**. Using a preregistered class, this event is used to add custom testcases you control!

***Note: Any masses or BlockTypes that have already been used will NOT be affected till the world is exited and re-entered!***

### Methods
#### getProvider()
Returns the custom provider so you may add your testcases.

### Example
Code:
```javascript
onEvent('vs.info.init', event => {
	//This script sets all blocks to 10 kg of mass and ignores BlockType
        //The passed state is for returning a true or false as to whether your new mass(es) and type(s) apply
	event.provider.addPredicateAndValues(state => true, 10, BlockType.NONE)
})
```

- - -

# Client Events
## ShipLoadClientEvent
This event goes in the `client_scripts` folder.

VS2 also has clientside implementation for their Ships to enable them to be properly rendered. This event is fired upon a Ship being loaded clientside.

### Methods
#### getShipObjectClient()
Returns the ShipObjectClient of the loaded ship

### Example
Code:
```javascript
onEvent('vs.ship.load', event => {
	// Remember, this is clientside!
})
```

## ShipRenderEvent
This event goes in the `client_scripts` folder.

This event is fired upon the ship being rendered.

### Methods
#### getShipObjectClient()
Returns the ShipObjectClient of the rendered Ship

### Example
Code:
```javascript
onEvent('vs.ship.render', event => {
    //Remember, this is clientside!
})
```