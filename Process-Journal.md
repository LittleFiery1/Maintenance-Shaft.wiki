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

## Changes to the Map

I've had 6 playtesters in 2 different groups. The groups had slightly different versions of the map. However, much of the feedback has been similar between both versions, as with the second version, I was mainly focused on fixing it so that it wasn't so easy to break and turn into an eldritch abomination. Still, here are the changes I made:

- I adjusted the pushblock, as before players could easily slip behind it while it was out and bring up all four layouts.

- I took additional measures to prevent the pushblock being unsynced from when the layouts come up (such as the pushblock going back into the wall while a layout is still out). Mainly, I discovered during my own testing that if a player is caught between the layout when it retracts and the floor, the layout would reverse direction and stay up for an additional 20 seconds (the delay I have set on it). Even when I adjusted the damage it inflicts to kill the player without mercy, the layout wouldn't go through them. It would even push the player's body through the floor if they did not click to respawn. Therefore, I had to adjust the stairs layout and the spider layout so that players could not go underneath the stairs.

- I added more weapons. This is the major difference between the first and second round of playtesting. I designed it so that a player who presses a button would land on a specific weapon. This, however, still didn't entirely work, as I learned.

## Playtesting

Three things have been noted:

1. It was very simple for people to camp the spawn area in both versions. In the second version, it wasn't an immediate strategy, but still was what they were doing by the very end.
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Playtesting_Info_1.png)

2. Almost all playtesters wanted more ammo/weapons. The second version of the map had a few weapons, though there was an exploit where someone could grab all of them at once, while the intention was for someone to be given only one depending on the layout selected.
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Playtesting_Info_2.png)

3. The spider layout has been heavily criticized. Most playtesters seem to agree that it's the least interesting, as it has the most empty ground space. This also has to do with how large the map itself is, as one playtester told me personally that it was too large.
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Playtesting_Info_3.png)

## The Future

Here are the changes I am planning on making:

- Adjust how the players spawn so that they cannot camp the upper platform. Mainly, I'm considering having the pushblock be instead a slope that players slide right off of when a layout is up. This is subject to change.

- I will reduce the size of the overall map.

- Adjustments will be made so that players have access to whatever weapon matches whichever layout at any time, rather than when they first press the button.

- The spider layout may be changed, though reducing the size of the map may work.

- I would like to change the names of each layout (which are displayed when the players hits the corresponding button). I would like to retheme the map to be a maintenance shaft, with each layout being a mechanical part of a large, mechanical abomination.

- The above I will attempt to theme the textures around.

# 4/17/2020
In regards to my previous goals:

- Reducing the size of the map/layouts was about as smooth as imaginable. The worst that happened was the third layout, which involved a lot of selecting and moving one unit to the left or right. Look at this:
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Maintenance_Shaft_Image_4.png)
...and imagine selecting every single one of those bars beneath the stairs. Even drag selecting didn't speed it up, as I had to be careful not to select something I didn't want to move. Next time I'll try creating a brush, then use the "select touching" or "select inside" tools to speed this whole thing up.

- I was sadly pressed for time and did not have time to implement this. What I realized is that I had to consider both how to isolate certain weapons when certain layouts were selected _and_ ensure that the player keeps sliding so that they don't hang around and camp the weapon spawner. The only way I imagined this being successful was to implement a system where multiple brushes that are angled would slide around to guide a player down a specific path, with the weapon at the mouth, where the player gets spit out. That would take plenty of planning.

- Resizing the map did make the former spider layout feel less empty. However, when considering the retheming of the map, I had an idea. I turned the spider into a fuel tank, as seen with these two screenshots: 
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Maintenance_Shaft_Image_5.png)
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Maintenance_Shaft_Image_6.png)
This would make the top more risky, as the player with more cover also could slip into the tank, putting them at a disadvantage.
Originally I was going to fill it with slime, when I discovered that liquids weren't entities, but rather just putting a texture on a brush. This turned out not to work; as dumptruck_ds informed me (video here: https://www.youtube.com/watch?v=m8Q28utZsPs), liquids can't move. What I discovered was that when you try, they become solid. So I emptied it. I think this works to a degree as well, as if a player slips into the empty tank, they're a sitting duck for other players.

- The layouts have been renamed "Waterworks," "Power Nodes," "Pistons," "Fuel Tank."

- Strained for time, I was not able to add many architectural details or lights. For a moment I hoped I could place some really bright lights in the corners to cover the whole map; however, the whole map's lighting is rendered at the start, so the layouts underneath the main room were pitch black as a result, meaning to fix that I'd have to place lights as appropriate for those.

However, something I'm mostly proud of is the texturing. Here's other screenshots:
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Maintenance_Shaft_Image_1.png)
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Maintenance_Shaft_Image_2.png)
![alt-text](https://github.com/LittleFiery1/Quake-The-Spinning-Corridor/blob/master/Maintenance_Shaft_Image_3.png)
While taking a 16x16 texture and ballooning it up like the gear texture in the first screenshot sounds like a bad idea in most circumstances, I rather like it. I think it creates an impression that the player is in a massive mechanical monstrosity. While the walls don't look very good up close, the contrast with how compact the textures of the layouts are I think draws attention away from that. I also think the visual theme for each layout is distinct. I'm happy with how the fuel tank turned out as well, seen previously. 

The only one I really wish I'd done better on was the Piston's layout, also seen previously (the image with the beige stairs). For one thing, it blends together too much. For another, I didn't apply details that would increase their resemblance. For instance, I could have detailed the bars underneath the stairs to resemble pistons in a car engine by creating sections with increased girth.

Overall, I'm glad with some of the visual details, but would like to continue working on this if I can find more time at a later date.