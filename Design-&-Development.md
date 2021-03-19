## Playtesting & Feedback

During the playtesting, a few matters cropped up, both reported by players and observed by myself during the playtest. In summary, these were;
* Somewhat difficult to land / stop quickly (issue with level of drag on the player rigidbody)
* Enemy interactions & combat were lacking
* More realistic physics for the water / pool
* Keeping track of progress
The playtesters also emphasised that it felt like an exploration game - which is great, but I wanted it to feel a bit more of an action platformer in addition to that.

The below design choices were informed by the feedback coming from players during the playtest.

## Ancient Mountain Halls

Set in the ancient ancestral home of the dwarves, the primary guiding principle in the level design is to create a space that feels carved from the rock - underground, somewhat dark, without being overwhelmingly claustrophobic or so dark that the player struggles to make out crucial details. To that end I used diagetic lighting almost exclusively. 2 objects are lit by their own dedicated non-diegetic lighting - the player (to ensure he is always visible) and the exit door (to show the players their goal). Other lighting in the level comes entirely from wall-mounted torches which cast a yellowish light.

I used a combination of natural tiles (grass, water, earth) and man(dwarf)-made (carved stone walls & pillars, iron chains, wood door) both for visual variety and to mark the level as a sort of "transition" area between the natural underground world and the built environment of the dwarven stronghold.

All interactables that the player uses are man-made, solidifying the feeling of ownership the player should feel over the area - the pigs are invaders, hostile and alien, while this is the player's environment which they can manipulate and control.

## UI & in-level guides

To minimise frustration and ensure the player doesn't feel lost, I used a combination of UI and level design prompts. The torches lay out a rough path through the level, lighting the way. When the player is near the first interactable, a floating prompt appears above it, showing them which button to press, acting as a kind of tutorial. A small UI prompt in the bottom right shows the player the controls to see the full map (to contextualise their movement), while a further prompt in the top left shows the remaining number of enemies to be defeated (or congratulates the player when all are defeated).

If the player reaches the exit door without having defeated all enemies, a prompt informs them that to progress they must finish off the last enemies. 

The final design (hopefully) balances giving the player enough information to play without feeling overwhelming or like hand-holding.

## Miro Moodboard

![](https://imgur.com/hgl76jJ.png)

