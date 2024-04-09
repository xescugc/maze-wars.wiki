# Why
<!--
* Why is this feature being made?
* How will it make the final experience better for the player?
-->

Sending units is one of the core features of the Game

# Goals
<!--
* A quick bullet point list of the values that are driving this feature
* Make these measurable and relevant
-->

* Allow the Player to send units to the next line
* Sending units also increases the Income of the Player and decreases the Gold

# High Level Summary
<!--
* What is the feature and how will it work?
* What kind of work needs to be done to complete this feature?
* Give just enough detail to provoke curiosity, without worrying about specifics
-->

The Player can choose between 10 units to send, every one of those units have a different set of stats and abilities. Some of those abilities increase the Unit while others will increase stats on the surrounding units (Auras).

When a unit is sent the Player gains income for that unit (each unit has a different income) and costs gold (each unit has a different gold cost)

# Illustration
<!--
* Depict an example of the feature in use
* Keep it succinct — ideally just one image
* Concept art is great as long as it conveys what the team needs to understand
-->

# Examples
<!--
* Walk through a complete, step-by-step experience of using the feature
* List visual communication, interactions, and results that should occur at each step
-->

If the Player chooses to send a unit it'll click (or use the Keybind) to send a unit to the next line.

# Break down
<!--
* Explain how each component, variation, or sequential stage of the feature works
* Include images or videos if possible to help the reader imagine the in-game experience
* Split each chunk into its requisite parts:
  * Tech – stuff that needs to be programmed
  * Art – assets which need to be created
  * Sound – audio cues to help support the feature
-->

## Controls

Units can be sent by clicking on the icon of the Unit or by pressing the Keybind associated with the specific unit

## Mechanics

Units will appear on the next line and follow the shortest path to the end of the maze that the Player may have build.

Units only move Up, Down, Left and Right, there are no diagonal moves.

The abilities of the Units are still TBD but this can be the some of them:
* Auras
  * Speed
  * Armor
  * Health
  * Health regenerate
* Stats
  * Shield
  * Speed
  * Armor
  * Health
  * Health regenerate

Units move in different environments, for now only 2 defined:
* Terrestrial: Move by ground and follow the maze and can be attacked by any tower type
* Aerial: Move by air and cannot be blocked, those move straight down and can only be attacked by range towers.

## Visuals

The unit will appear on the top part of the next Line and move down.

Auras should be visible to the units there are affected by in a way that does not make it to obstructing to the view.

## Sound Effects

N/A

# Challenges & Connections
<!--
* Call out any special concerns or details that are relevant to your game
* What other features might interact with this one, and in what ways?
-->

Unit pathing is challenging and costly for the server so it has to be optimized to not be a blocking point.

Units are connected to the Unit Updates which allows for the units to become stronger and enables the abilities they have.

# Side Effects
<!--
What are your general rules for resolving conflicts with other features? (For example, “player movement input should take priority over movement caused by this feature”)
-->

Units should always follow the shortest path on the maze to the end.

# Integration
<!--
How will this feature be introduced to the player?
-->
