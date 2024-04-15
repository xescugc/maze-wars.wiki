# Objective
<!-- Specify the player experience and goal of the feature in one sentence, without going into details on how to achieve that.-->

Sending units is one of the core features of the Game

# Summary
<!-- Summarise the feature in one paragraph, or in a few bullet points. This is often written after the rest of the design is ready! -->

* Allow the Player to send units to the next line
* Sending units also increases the Income of the Player and decreases the Gold

# Detailed Design
<!-- The nitty gritty of the feature: its details, how it works, and how the player experiences it. Divide this into several sub-sections if needed, but don’t leave anything out. Keep in mind that bullet points, diagrams, and mock-ups are superior to walls of text! -->

The Player can choose between 10 units to send, every one of those units have a different set of stats and abilities. Some of those abilities increase the Unit while others will increase stats on the surrounding units (Auras).

When a unit is sent the Player gains income for that unit (each unit has a different income) and costs gold (each unit has a different gold cost)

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

# Design Risks
<!-- Highlight potential risks and concerns with the design and/or the feature itself, to be addressed by the team in design reviews, etc. -->

Unit pathing is challenging and costly for the server so it has to be optimized to not be a blocking point.

# References
<!-- Good designers copy, great designers steal! Include any relevant references for the design here, be it articles, studies, screenshots from other games with similar features, etc. -->
