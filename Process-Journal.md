# 3/4/2020
So, I thought geometry movement in Quake would be at the very least something as simple as telling a piece of geometry to go from point A to point B. Not so simple. It appears the built in functionality for this involves attaching specific functions to specific objects. So for instance, there's a platform function where a brush moves up when being stood on and moves down when empty. Attaching a button to them will put them in the air and bring them down when it's pressed. Yes, it's all that specific. The doors function seems more flexible, as it can actually control the angle they move, so there's a good chance I'll use that instead. Even then, however, I don't know if I can have the "doors" remain in position for as long as I need them to. Certainly not until another button is pushed. So it push comes to shove, I will have to reconsider how this map will be designed. I would at least like to keep the concept of the geometry constantly shifting around the players, or even under their feet.
EDIT: Also leaving the original layout map here:
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Quake_Multiplayer_Map_Layouts.png)

# 3/12/2020 (currently 4:20 AM)

Ooohhh and for a brief moment I thought this would be easy.
I tested Quake's door and button functionality earlier this week, and for once it went exactly as planned. But then tonight I ran into two bugs:

One, if two doors are inside one another, pressing a button to activate one will activate them both, apparently. To get around this I essentially positioned the layouts beneath one another. They can go through each other, but they just can't start inside one another. However, this lead to another bug:

Two, if a door moves too far a distance, it turns invisible. This was a problem with the last layout I created. There was thankfully a lot of space between that one and the one before it, so I could move it close enough to the destination to avoid the glitch. If worse had come to worse, I could have condensed condense all the layouts so they could.

In terms of design issues, I hadn't planned out how I would prevent players pushing multiple buttons and bringing up multiple layouts at once. My initial plan was to include a slanted plane with each layout that would shove the player off the platform as it came out of the ground. However, then I discovered that doors could trigger other doors. As such, I could implement a brush that would push the player right off, as well as block players that respawn up there from hitting more buttons.

Here's a link to a video that is almost up to date, though the pusher block is a little thinner than it is now: https://youtu.be/y9sKjM521fI

# 4/15/2020
Well, it's been a while. To tell the truth it slipped my mind to update this given everything. So I'll sum up what's happened.

## Playtesting