#  Orthot 

## Overview
Orthot is a 3-dimensional puzzle game.  Each puzzle within orthot is a self-contained challenge in which the goal is to travel from an entry point to an exit point.  Each puzzle is an arrangement in 3 dimensions of objects which a controllable player-avatar interacts with and which interact with each other.  Puzzles can vary greatly in complexity:  Possibilities ranges from simple and straightforward or maze-like levels to extremely complex challenges which make use of [hidden] internal game mechanics.  

## Game Concepts
### Time
In-game time progresses in fixed intervals called "ticks".  Generally, each tick is set to take 1/5th of a second (other intervals may be set on individual puzzles).  All movement which takes place within a tick occurs simultaneously (moving objects do not "take turns" based on object-type, position, or order-of-creation, though there is unavoidable bias involved when movement triggers additional movement within a tick).
  
### Space
All of puzzle-space is laid out in a voxel-like manner.  All positions are discrete (whole-integer without subdivisions or fractional positions) and may be visualized as cubes.  Objects occupy exactly one space (or "cube") 

### Movement
All movement takes place in exactly one tick and moves an object from its current position to a neighboring position.  

### Blocks
Generally, interactive objects are cube-shaped objects with various properties.  The main distinction which each type of block has is how it reacts when pushed.  Walls are completely immobile.  "Pushblocks" move one space forward if the space is open.  Crates are lightweight (entire rows of them can be pushed) and a bit rough (the entire column will move if the crate at its base moves).  Ice-blocks are slippery and will retain momentum when pushed.  There *might* even be a certain sort of block *might* be somewhat dangerous, on account of excessive weight...

### Attachments
Some blocks may have additional objects attached to one or more sides.  Ladders allow you to climb up onto the block.  Buttons trigger other puzzle mechanics when pressed (such as opening or closing other paths).  Portals allow instantaneous travel to other areas (see below)

### Gravity
Unsupported objects fall, just as in real life.  

### Creatures
Creatures have volition and will move on their own.  Creatures are quite dangerous and will defeat any Players which get too close.  

### Items
Items are objects which may be picked up and carried around.  Some items alter puzzle mechanics (such as swim-trunks which allow Player to swim and dive in water instead of drowning).  Some items may be manually activated for specific effects.  Some items are automatically activated (such as keys upon encountering locks).  Items *occasionally* are more dangerous than creatures.

### Portals
Portals are topological features which allow instantaneous travel.  Space which is adjacent to a portal is treated as adjacent to the destination of the portal.  Most portals are simple two-way links.  Some portals are one-way links.  Some portals are groups of portals which all link to each other (based partly on which portals in the group are obstructed and partly on a hidden internal ordering).  

## Technical Details / Internal Complexities

### Directions
Directions are represented as three absolute-space vectors:  Heading, Up, and Forward.  Heading is which direction something points toward.  Up and Forward are orienting vectors to keep graphics and logic consistent under geometric transformations (mainly when crossing portals).  

### Force
A force is the starting point for moving an object.  A force has strength, a primary object, and position, heading, and orientation at both its origin and its destination.   A force operates directly on the primary object and on any obstructing objects at the destination.

### Force Propagation
Forces applied to objects are propagated forward to adjacent objects.  Object force propagation handlers determine how the force affects the object (nothing, pushes, crushing, trigger event, etc).  

### Indirect Force Propagation
Indirect forces are forces which are are applied to adjacent objects as a side-effect of the movement of a moving object.  This would be for shearing (object rubbing against each other), gravity (vertically stacked objects falling together), and riding (vertically stacked objects moving when something pushes a lower object).

### Topology/Portals
Portals are topological features.  An object which is adjacent to a portal is treated as adjacent to the portal's destination.  Objects cross portals and objects interact through portals.  Forces which cross portals (both direct and indirect) are subject to geometric transformation (the destination-portal orientation will be applied to the destination-orientation and the destination heading will be rotated to match)

### Movement Engine
The movement engine accepts forces, processes them, triggers collision logic for what collides, and triggers movement for anything that is not impeded by moving objects. Collisions with fixed objects are handled by object movement handlers.  The movement engine processes forces once per tick.  All forces are treated as concurrent and it attempts to handle them in a consistent and unbiased manner.  The movement engine can accept additional forces while processing (allowing forces to trigger other forces).  If multiple forces are applied to a single object, all forces will propagate, but only one may result in movement - The movement engine selects the force with highest priority then highest strength, attempts to move the object, and if the move fails, it attempts lower priority/strength moves until one succeeds or all fail.

### Main Movement Process
The process to move an object is as-follows:
1.  perform a topological scan for the intended movement
2.  customize the force (mainly set force.strength and force.priority and anything else the move handler needs)
3.  Submit the force to the movement engine
4.  React to the force if and when it gets passed back to the move handler.  Typical reaction might be a traversal test, followed by either a relocation or a movement failure

### Surface Interactions
Closely associated with the movement engine are surfaces and surface interactions.  Surfaces should be paired up between adjacent objects and used to determine friction between the objects, which should then be used to determine how objects interact (move, ride, slide, stop, etc.)

### Simplified Movement
For non-volitional objects, the entire movement system is abstracted away.  These use "standard" movement logic which is based on physical properties (size, weight, etc) and surface interactions (surface vs surface friction).


### Fused Objects (unimplemented but under consideration)
Fused Objects would be a group of objects which are fused together and which move together or not at all (moving platform, for example).  To move, a fused object would submit a special grouped force to the movement engine.  The grouped force would be a collection of forces (one for each exposed edge ib the direction of movement) which all have to pass a test for impeding collisions for the grouped object to move.  Fused Objects should also account for portals (which may result in the fused object being sliced or colliding with itself in weird ways)

## History