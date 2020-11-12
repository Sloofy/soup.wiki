**Despite there being some writing on this page, the steps are incomplete. Please return when it gets finished!**

***

Despite what this mod may tell you, you can have all your hard work appear in Valve servers! Hooray! Bad news: It can only be done using a custom HUD. Boo. This is because HUDs have a process to allow their own custom textures replace some vanilla assets. You may recognize it from how certain HUDs have custom objective icons (ex. carts, capture points, etc). By employing the same method, we can have the class portraits use our own textures!

Because you most likely have your own HUD that has its own preloading rules, steer carefully.

## Get the materials in place
Firstly, let's talk importing our textures into the HUD we want.

1. Begin by navigating to `tf/custom/[YOURHUD]/materials/hud/`. If you do not already have this directory, create the folders necessary.
2. Here, we need to drop in Valve Material Files (.vmts), not our .vtfs. Inside those .vmts, we also need to change the directory of the requested textures. It's a tedious process for every single class. Fortunately, [you can download the contents of this repo and drop it in so you don't need to do that work.](https://github.com/Sloofy/class-vmts)
3. Back out. Inside those .vmts, the directory specifies every texture belonging to `tf/custom/[YOURHUD]/materials/vgui/replay/thumbnails/`. So, locate that directory, or make the folders if necessary. Drop all of our .vtfs into this folder.

## Having the HUD use our textures

## Preload