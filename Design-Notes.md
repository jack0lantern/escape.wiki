# Classes

## Person

The Person class represents a person (duh). The only person in the game right now is the player, but the idea is that in the future, we may have more Persons, like Non-Player Characters who each have their own inventory and stuff. Might make this an abstract class later.

![Person Hierarchy](http://yuml.me/diagram/scruffy/class/[PlayerController]->[Person])

Edit this: http://yuml.me/diagram/scruffy/class/edit/[PlayerController]->[Person]

## Interactable

Attach this script to any GameObject through the inspector and it becomes interactable. In other words, the player can click on it and it does something.

### Collectible

Attach this script and it can be collected and placed in the inventory of the player.

![Interactable Hierarchy](http://yuml.me/diagram/scruffy/class/[Collectible]->[Interactable])

Edit this: http://yuml.me/diagram/scruffy/class/edit/[Collectible]->[Interactable]