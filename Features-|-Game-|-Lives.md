# Objective
<!-- Specify the player experience and goal of the feature in one sentence, without going into details on how to achieve that.-->

Is one of the core features of the Game, when players reach 0 they lose.

# Summary
<!-- Summarise the feature in one paragraph, or in a few bullet points. This is often written after the rest of the design is ready! -->

Players start the game with 20 lives and they lose them when an enemy unit reaches the end of the Players line and they win one when a unit reaches the end of an enemy line.

# Detailed Design
<!-- The nitty gritty of the feature: its details, how it works, and how the player experiences it. Divide this into several sub-sections if needed, but don’t leave anything out. Keep in mind that bullet points, diagrams, and mock-ups are superior to walls of text! -->

Lives are the life span of the Player, Losing and Winning lives and declaring a winner looser once the conditions are met.

A Sudden Death mechanic will be implemented that if the match extends for too long (TBD time) every income tick the Players will lose 1 live until they reach 1 so the next unit passing through would be the end of it.

# Design Risks
<!-- Highlight potential risks and concerns with the design and/or the feature itself, to be addressed by the team in design reviews, etc. -->

# References
<!-- Good designers copy, great designers steal! Include any relevant references for the design here, be it articles, studies, screenshots from other games with similar features, etc. -->

