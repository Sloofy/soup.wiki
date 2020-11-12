## Prerequisites
> * [Recommended] GIMP ([Website](https://www.gimp.org/))
> * VTFEdit ([Archive](https://nemstools.github.io/pages/VTFLib-Download.html), [Valve Developer Wiki](https://developer.valvesoftware.com/wiki/VTFEdit))

***

The Spy is interesting, in that he has the power to turn invisible and disguise as anybody on the server, even his own teammates! To indicate that he's cloaked, the game uses a transition texture that's half-invisible (referred to as a "tint" or a "halfcloak"), and then a nearly transparent image of your class, featuring a team-coloured outline (referred to as a "cloak"). A normal texture is also used to indicate the usable space and for simulating depth.

***

## Generating the normal map [^](https://github.com/Sloofy/soup/wiki/Spy's-Cloak-and-Disguise-Textures)
We want a normal map because the shape of our class portrait is most likely different from Valve's art. It will then allow us to alter the silhouette for the rest of the steps. Imagine if we took a square shaped hole to fit a circle. We'd want to morph that hole so the circle fits.

This map also dictates what should appear in a class. Anything not mapped out in the normal map will not appear in any of the cloaking textures.

There are many ways to create a normal map, but the method here will be using GIMP.

1. Open your generic class portrait into GIMP (The team colour should not matter).
2. At the top, navigate to **Filters > Generic > Normal Map**. The default settings are fine, so apply the effect.
3. Export it, save it using VTFEdit as `class_[CLASSNAME]_normal.vtf`. If I were to make a Scout normal map, the normal map's name would be `class_scout_normal.vtf`.

**Example**

![Scout normal map example](https://i.imgur.com/O8eOuLt.png)

**IMPORTANT:** Note that the same normal map is used for both teams. As such, do not make the mistake of specifying a team name inside the file name (ex. A Soldier normal map should be just `class_soldier_normal.vtf`, and Sniper's normal should be `class_sniper_normal.vtf`. This goes for every class).

## Creating the transition texture (tint) [^](https://github.com/Sloofy/soup/wiki/Spy's-Cloak-and-Disguise-Textures)
Every class will have a transition texture for cloaking -- from this point referred to as a "tint". The tint is also easy to replicate the effect of.

1. Open your generic class portrait into your preferred program of choice.
2. Reduce the transparency of the class portrait layer to around ~75%.
3. In the background, fill it with white.
4. Export it, save it using VTFEdit as `class_[CLASSTEAM]_tint.vtf`. If I were to make a BLU Soldier tint, the tint's name would be `class_soldierblue_tint.vtf`. As a careful reminder, the internal name used for the BLU team is **blue**, not **BLU**!

**Example**

![BLU Soldier tint example](https://i.imgur.com/aq9ljtO.png)

## Creating the cloak texture [^](https://github.com/Sloofy/soup/wiki/Spy's-Cloak-and-Disguise-Textures)
With the cloak texture, the goal is to have a team-coloured outline and a nearly transparent class portrait. Again, there are many ways to do this, but for this step we'll be using GIMP once more.

1. Open your generic class portrait into GIMP.
2. Using the **Fuzzy Select Tool** (Called the magic wand in other programs), select the areas outside of the class.
  * While it may seem like a decent idea to select even the tiniest gaps, a clean silhouette may be preferred. Experiment at your leisure.
3. Once the selection is complete, invert the selection by navigating to **Select > Invert** or by hitting **CTRL+I**
4. Go to **Edit > Stoke Selection**, and [use the appropriate team colour.](https://www.teamfortress.com/artwork.php) For the line width, this depends on your preference. For SOUP, I used a 13 pixel width. **(BEFORE SETTING THE OUTLINE, MAKE SURE TO HAVE THIS STEP ON ITS OWN SEPARATE LAYER)**
  * Remember that the normal map we made earlier dictates the silhouette, so having the outline clip on the border of your image canvas is fine. The only part of the outline that will matter is what's inside the character silhouette, not out.
5. Replace the background with a semi-dark grey. For SOUP, I used #c5c5c5.
6. Lower the transparency of our character to ~5% (In-game, you can still make out a bit of the class you're disguised as, even when fully cloaked! This step is to add that detail).
4. Export it, save it using VTFEdit as `class_[CLASSTEAM]_cloak.vtf`. If I were to make a RED Medic cloak texture, the texture's name would be `class_medicred_cloak.vtf`.

**Example**

![RED Medic cloak example](https://i.imgur.com/7zPVbe7.png)

## Let's actually test it out! [^](https://github.com/Sloofy/soup/wiki/Spy's-Cloak-and-Disguise-Textures)
Before we can (apologies on the viewbait), let's make sure that our files are appropriately placed. This should not be any different from where we placed our original class icons, but never that bad of an idea to check.

Under `tf/custom/[YOURMOD]/materials/hud/`, we should have the following files (if we were doing Scout, for example. All other classes will follow a similar structure):
* `class_scoutred.vtf`
* `class_scoutred_tint.vtf`
* `class_scoutred_cloak.vtf`
* `class_scoutblue.vtf`
* `class_scoutblue_tint.vtf`
* `class_scoutblue_cloak.vtf`
* `class_scout_normal.vtf`

***

Once you have a class done, boot up the game in a private server with mods enabled and see if it works! If not, make adjustments where necessary.