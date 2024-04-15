# Objective
<!-- Specify the player experience and goal of the feature in one sentence, without going into details on how to achieve that.-->

Gold and Income are one of the gameplay pillars.

# Summary
<!-- Summarise the feature in one paragraph, or in a few bullet points. This is often written after the rest of the design is ready! -->

Gold is needed to send units, build towers and update both of those. 

Income is the amount of gold the user will recurve every 15s, which is the income timer.

* Every 15s the user should revive the accumulated income in gold.
* Gold should be able to be expended in the game without ever being negative. 

# Detailed Design
<!-- The nitty gritty of the feature: its details, how it works, and how the player experiences it. Divide this into several sub-sections if needed, but don’t leave anything out. Keep in mind that bullet points, diagrams, and mock-ups are superior to walls of text! -->

Income is gain by sending units, every unit has a different income value. Then when the unit is sent the income value is added to the total income of the player and every 15s that income is covered into Gold. 

Guild is gain by killing units, every unit gives a different amount of gold, and ever 15s from the player income. 

Player starts with 25 income and 40 gold every game.

Player will see this values at all time

To complete the feature income and guild need to work as described before 

# Design Risks
<!-- Highlight potential risks and concerns with the design and/or the feature itself, to be addressed by the team in design reviews, etc. -->

# References
<!-- Good designers copy, great designers steal! Include any relevant references for the design here, be it articles, studies, screenshots from other games with similar features, etc. -->
