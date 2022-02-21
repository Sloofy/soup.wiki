Everyone's got an opinion on the default HUD: it either looks good, bad, or it can be improved upon. Most people generally fall within the second camp and replace the thing outright with a custom HUD. SOUP falls into the last camp of improving upon the default HUD. But what if -- and a novel idea here -- you combined both the best of a custom HUD and an improved upon default HUD? You get SOUP + whatever HUD you'd like. Check that out, UN. Unity _is_ something we can accomplish.

The general guideline to this process is as follows, and this should apply to most HUDs.

# Merging SOUP art with a custom HUD
1. [Download the latest art only install of SOUP](https://gamebanana.com/mods/download/26400).
2. Install and setup your custom HUD. You should read whatever instructions are provided to you by the HUD developer.
3. With SOUP, copy the **materials/** and **scripts/** folders and merge them into your custom HUD.
4. That should be it.

**NOTE**: You should have something that looks like this at the end if you're using ToonHUD
![Example](https://images.gamebanana.com/img/ss/posts/620af62645067.jpg)

# The simpler method
Starting with SOUP v1.8.1 (which may not be out yet when you read this), you can install a custom HUD and SOUP together without merging at all. Whichever method you choose to do, there are issues that you might want answers to.

# Removing SOUP backgrounds
There's a good chance your HUD uses a custom main menu background. I can't deny it, they do look cool. But with the previously mentioned method, you'll be stuck with using SOUP's lame-ass stock recreations! If you prefer the look of your HUD's backgrounds, **do not copy materials/console/**. 

‼️ **ATTENTION** ‼️ In materials/console/, there are the main menu character renders. While you may not want the backgrounds, you may want the characters. If that's the case, **copy the materials/console/characters/ folder into your custom HUD**.

# Script issues (broken disguise kit or missing main menu renders)
Of course, there might be another issue that arises because of the scripts folder. I'll spare you the details for now, but SOUP takes advantage of a few scripts to better enhance the experience. For more popular HUDs, **scripts/chapterbackgrounds.txt** and **scripts/mod_textures.txt** might get used, and overwriting those files with SOUP's might cause breakage. In the former's case, this determines which main menu characters and backgrounds appear (a HUD such as [FlawHUD](https://github.com/CriticalFlaw/flawhud/blob/master/scripts/chapterbackgrounds.txt)). In the latter's case, the disguise kit's menu might be broken (this might effect [budhud](https://github.com/rbjaxter/budhud/blob/master/scripts/mod_textures.txt)). 

## In the end, if you're seeing breakage with combining the two, the best course of action to take is to **not overwrite any script files using SOUP's own and instead use the HUD's own scripts**. 

At worst, you'll lose BLU team and robot Engineer from the main menu, as well as high resolution class selection images. For the latter case, **you can use the customization module to remove the mod_textures.txt dependency.**

The best case scenario is to manually find the relevant SOUP changes and merge the two scripts to create perfect compatibility. This, however, takes some knowledge of HUD editing and knowing what to search for. I'll slide a tip over, though: it should be allowed to make a compiled list of HUDs that suffer script merging issues and offer pre-made solutions to fix them. Just a thought.
