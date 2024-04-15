# Objective
<!-- Specify the player experience and goal of the feature in one sentence, without going into details on how to achieve that.-->

Placing towers is one of the core features of the Game, they are used to build a maze to avoid the enemy units to reach the end.

# Summary
<!-- Summarise the feature in one paragraph, or in a few bullet points. This is often written after the rest of the design is ready! -->

* Allow the Players to place towers
* Make the feeling of placing towers pleasant and easy

# Detailed Design
<!-- The nitty gritty of the feature: its details, how it works, and how the player experiences it. Divide this into several sub-sections if needed, but don’t leave anything out. Keep in mind that bullet points, diagrams, and mock-ups are superior to walls of text! -->

The Player will be able to choose between 2 types of towers:
* Range: Can attack any unit at a longer range
* Melee: Can attack attack terrestrial units at close range

Each one has a different set of stats and cost different amounts of Gold to place.

Towers also attack and kill the units which provides gold to the Player equal to the income the Unit gave the Player that sent it.

Placement of towers is limited to 16x16 tiles while they are 32x32 so when moving the mouse to place it it'll jump in those 16x16 making it easy to align it with the other towers and leaving the right amount of space for units to pass through.

Towers should not be able to block the units path completely, the maze should always have a valid path through it.

Towers can be updated into more powerful towers which provide different abilities (TBD) to the tower:
* Slow tower
* AOE tower
* Beam high dps units with shield
* Slow attack high damage against units with shield
* Melee units (very log recharge but very high damage)
* Others (TBD)

# Design Risks
<!-- Highlight potential risks and concerns with the design and/or the feature itself, to be addressed by the team in design reviews, etc. -->

# References
<!-- Good designers copy, great designers steal! Include any relevant references for the design here, be it articles, studies, screenshots from other games with similar features, etc. -->
