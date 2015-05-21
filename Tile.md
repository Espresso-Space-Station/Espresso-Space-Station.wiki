Tiles are the basic building block of the game.

They will contain layers in this order, starting from the bottom

1. Space
2. Floor
3. Environment
3. Wall/Character


###Space

Properties
* Cold
* No air
    - no air pressure
    - can't breath
    - boiling
* Radiation

###Floor
Floors will have a stack of objects, indicating the ordering of objects in it.

Some properties of floor objects

* Blocking: Separates elements, stops stuff from leaking into space
* Connections: Wires, pipes, ducts, breaking these causes different effects.  Probably should be able to be combined a bit
* Floor: allows walking, a place for things to sit and be on fire
* Other stuff I'm sure

###Environment

Contains stuff that happens in places, such as an ion storm in space, air in the space station, fire, miasma, all dropped items