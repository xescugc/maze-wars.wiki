# Why
<!--
* Why is this feature being made?
* How will it make the final experience better for the player?
-->

Placing towers is one of the core features of the Game, they are used to build a maze to avoid the enemy units to reach the end.

# Goals
<!--
* A quick bullet point list of the values that are driving this feature
* Make these measurable and relevant
-->

* Allow the Players to place towers
* Make the feeling of placing towers pleasant and easy

# High Level Summary
<!--
* What is the feature and how will it work?
* What kind of work needs to be done to complete this feature?
* Give just enough detail to provoke curiosity, without worrying about specifics
-->

The Player will be able to choose between 2 types of towers:
* Range: Can attack any unit at a longer range
* Melee: Can attack attack terrestrial units at close range

Each one has a different set of stats and cost different amounts of Gold to place.

Towers also attack and kill the units which provides gold to the Player equal to the income the Unit gave the the Player that sent it.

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

Player chooses to place a tower and it can be done by clicking the tower icon or using the keybind and then with the mouse place it wherever the Player wants.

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

Towers can be created with the keybind or by clicking on the tower icon, then the Player has to place them on the line assigned to it.

## Mechanics

Placement of towers is limited to 16x16 tiles while they are 32x32 so when moving the mouse to place it it'll jump in those 16x16 making it easy to align it with the other towers and leaving the right amount of space for units to pass through.

Towers should not be able to block the units path completely, the maze should always have a valid path through it.

Towers can be updated into more powerful towers which provide different abilities (TBD) to the tower:
* Slow tower
* AOE tower
* Beam high dps units with shield
* Slow attack high damage against units with shield
* Melee units (very log recharge but very high damage)
* Others (TBD)

## Visuals

When clicking/keybind the tower it'll appear on the Player mouse so it can be placed in the desired position.

Tower attacks should have a visual feedback of when they are attacking and when the projectile (if range) is moving and hitting.

## Sound Effects

When attacking.

# Challenges & Connections
<!--
* Call out any special concerns or details that are relevant to your game
* What other features might interact with this one, and in what ways?
-->

Is connected to the Updating of the Towers.

# Side Effects
<!--
What are your general rules for resolving conflicts with other features? (For example, “player movement input should take priority over movement caused by this feature”)
-->

# Integration
<!--
How will this feature be introduced to the player?
-->
