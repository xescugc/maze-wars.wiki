# Why
<!--
* Why is this feature being made?
* How will it make the final experience better for the player?
-->

We need to be able to update units to make the game scale up on time. On
the WC LTD mod there is no unit update and this is one of the main differences. On
the mod there are a lot of units which each one is stronger than the one before in
one way or other. To avoid having 100 units the update will allow the same result.

Will also make the Game more challenging as on updates the Player will be able to choose
abilities for the unit making it more customizable.

# Goals
<!--
* A quick bullet point list of the values that are driving this feature
* Make these measurable and relevant
-->

* Allow the Player to update Units
* Allow the Player to choose different specific abilities on updates

# High Level Summary
<!--
* What is the feature and how will it work?
* What kind of work needs to be done to complete this feature?
* Give just enough detail to provoke curiosity, without worrying about specifics
-->

Every one of the 10 units have a different set of stats, when updating the units those
stats will be improved by a % amount.

When updating the units, at one point the Player will be able to choose between 2 unique
abilities of the Unit, there will be 3 stages in which that is possible for the 3 typical
stages of a game: Early, Mid, End. Each one of those will be more stronger or more relevant.

The update will be done by levels and in some specific levels the player will choose the abilities,
as an example at level 20-50-80 is when the abilities will be chosen.

NOTE: A potential alternative would be that instead of having units level up they could have directly
tiers, 3 tiers as defined before. This approach is simpler for the user to use but potentially less
engaging as making small updates is more engaging than making a big update. With small updates the Player
can feel it's getting stronger bit by bit instead of big chunks.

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

The Player chooses to update a unit and increase the level of it until the stage of
ability choosing which then will need to do that.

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

There will be a keybind for the update of everyone of the units

## Mechanics

The main mechanic that will be hard to implement is the abilities that are Auras that affect units around
as it's something that will need to be recalculated on every TPS of the Game and apply those Auras to the
other Units.

Updating itself it's just as power increase and level count until the ability is chosen

## Visuals

Just the Auras that need to have a visual feedback of which units are affecting or which unit owns the Aura

## Sound Effects

N/A

# Challenges & Connections
<!--
* Call out any special concerns or details that are relevant to your game
* What other features might interact with this one, and in what ways?
-->

With units and towers as the auras affect on the damage towers could to the units

# Side Effects
<!--
What are your general rules for resolving conflicts with other features? (For example, “player movement input should take priority over movement caused by this feature”)
-->

# Integration
<!--
How will this feature be introduced to the player?
-->
