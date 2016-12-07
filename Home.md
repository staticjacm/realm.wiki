# Realm Project

## Types
The design of the game is fairly simple. There are some general types of things in the game universe:

* Worlds - which contain all agents and rooted objects
* Agents - aren't attached to a grid (they have floating point positions)
* Rooted Objects - are attached to a grid (they are rooted ;) in place)

### Agents
Agents have some subtypes:

* Entities - agents which move around and do things in the world
* Shots - exchange information between agents, the grid and the world

### Rooted Objects
These also have some subtypes:

* Walls - (usually) block agents' movement
* Grounds - don't block agents' movement

## Actual Types
That is the really ideological way of looking at the already implemented types. Here's the actual list of implemented types:

* Vector2!T - So you don't have to write each vector component out each time
* Vector2f - A Vector2!float
* Animation - Controls the timing of display of lists of images
* Grid!(T, V) - Template for a grid which rooted objects can be placed in
* World : Grid!(Area, float) - Controls what areas reference which agents and rooted objects
* Metaobject - A device for world generation
* Area - The primary collision detection device for agents and rooted objects and contains the references for the rooted objects
* Rooted - Rooted to the floor, they don't move
* Wall : Rooted - A rooted object
* Ground : Rooted - another rooted object
* Agent - An object that can move independent of the grid, has velocity and mass information as well
* Entity : Agent - An Agent that has the ability to attack, has stats, etc
* Structured Entity : Entity - An Entity which has one Weapon, one Accessory and one Armor and can hold N items
* Shot : Agent - An Agent primarily intended for Agent-Agent interaction
* Drop - Holds items to be picked up by Entities
* LList!T - A simple linked list of T's
* Item - The superclass for Armors, Accessories, Weapons (and any other item-like things implemented later) so that they can be placed into drops
* Armor - Protects Structured Entities by increasing their stats
* Accessory - Has usually passive effects on Structured Entities
* Weapon - Produces shots when used by Structured Entities
* Material - A special type which modifies what happens when Agents and Rooted objects collide

Some of these types, will be extended by particular types that will actually appear obviously in the game:

* World
* Entity
* Shot
* Structured Entity
* Accessory
* Weapon
* Armor
* Wall
* Ground

There are many times more *Particular* types than these base types. The Particular types are primarily where the interesting things in the game go on.
