# Objective
<!-- Specify the player experience and goal of the feature in one sentence, without going into details on how to achieve that.-->

We need to be able to update units to make the game scale up on time. On
the WC LTD mod there is no unit update and this is one of the main differences. On
the mod there are a lot of units which each one is stronger than the one before in
one way or other. To avoid having 100 units the update will allow the same result.

Will also make the Game more challenging as on updates the Player will be able to choose
abilities for the unit making it more customizable.


# Summary
<!-- Summarise the feature in one paragraph, or in a few bullet points. This is often written after the rest of the design is ready! -->

* Allow the Player to update Units
* Allow the Player to choose different specific abilities on updates

# Detailed Design
<!-- The nitty gritty of the feature: its details, how it works, and how the player experiences it. Divide this into several sub-sections if needed, but don’t leave anything out. Keep in mind that bullet points, diagrams, and mock-ups are superior to walls of text! -->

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

The main mechanic that will be hard to implement is the abilities that are Auras that affect units around
as it's something that will need to be recalculated on every TPS of the Game and apply those Auras to the
other Units.

Updating itself it's just as power increase and level count until the ability is chosen

# Design Risks
<!-- Highlight potential risks and concerns with the design and/or the feature itself, to be addressed by the team in design reviews, etc. -->

# References
<!-- Good designers copy, great designers steal! Include any relevant references for the design here, be it articles, studies, screenshots from other games with similar features, etc. -->
