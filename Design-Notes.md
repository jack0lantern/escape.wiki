# Features

## Controls
* Movement: WASD or Arrow keys
* Look around: Mouse
* Interact/Get Item: left click
* Open/Close Inventory Panel: I or E
* Freeze Camera View (still can move): F
* Pause: esc

## Win Condition

Walk outside the walls. Display some kinda win screen (rn it's just a text saying 'You win!')

## UI

Interactions are directed by the cursor position. When the crosshair is visible, that is the center of the screen. When the cursor is visible, it's wherever the cursor is.

The start screen shows the game scene, but in paused mode so the player can't actually interact with it until they click start. 

# Classes

## Person

The Person class represents a person (duh). The only person in the game right now is the player, but the idea is that in the future, we may have more Persons, like Non-Player Characters who each have their own inventory and stuff. Might make this an abstract class later.

![Person Hierarchy](http://yuml.me/diagram/scruffy/class/[PlayerController]->[Person])

Edit this: http://yuml.me/diagram/scruffy/class/edit/[PlayerController]->[Person]

## Interactable

Attach this script to any GameObject through the inspector and it becomes interactable. In other words, the player can click on it and it does something.

### Collectible

Attach this script and the GameObject can be collected and placed in the inventory of the player. You should assign it a sprite (basically, an image from Resources/Sprites/Items), or else it will show up as a purple question mark in the inventory panel.

![Interactable Hierarchy](http://yuml.me/diagram/scruffy/class/[Collectible]->[Interactable])

Edit this: http://yuml.me/diagram/scruffy/class/edit/[Collectible]->[Interactable]