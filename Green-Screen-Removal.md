## Prerequisites
> * Krita ([Website](https://krita.org/en/))

***

The most time consuming part of developing for SOUP has been the removal of green screens for the final render. A lot of time has been put into the research of how to make a decent looking product without green artefacts showing through. In the end, this is the process I've discovered -- two of them, actually. They're not perfect, but these are the methods I've employed. As always, these steps will be detailed in Krita, but you might be able to accomplish this in other similar programs.

# Method 1
This method is transcribed off of [this tutorial by KatVerse](https://youtu.be/vp-zSFOnH0I). I'd suggest giving it a watch if you prefer a video format. Otherwise, the steps are simple.

1. Import your desired image into Krita as a new document.
2. Using the fill bucket, erase the green screen.
3. Create a new layer above your image.
4. Set the settings to "alpha only" and the layer set to "Colour". With these settings, you'll only be able to draw within the non-transparent area.
5. Using the freehand brush tool (B), paint around the outline of your focus. You should constantly use the colour closest to the edge with the eyedropper tool (the shortcut is left CTRL).
6. That should be it.

There are pros and cons to this setup, however.

### Pros
* **It's accurate**; you should always have a perfect removal of the green screen as long as you put in the time and effort to put through with it. It'll also preserve the most of your original art.

### Cons
* **It's slow**; this is the reason why I use method 2 nowadays. If you try to do this process on anything of a smaller scale, you'll have a solid result worth the time. However, SOUP contains over a hundred renders with several revision updates. This method could take 10-20 minutes per render. If you add that up for SOUP's development, this is around 22 hours for the current roster of renders, which is being generous. More realistically, it's probably closer to over a hundred hours of this method.
* **It has its own artefacts**; you'll be left with a weird white halo by the end of this process. Not as bad as green, but still not great.

# Method 2
This is the new method for SOUP, and it essentially resolves the two issues in method 1. You'll never believe how simple it is.

1. Import your desired image into Krita as a new document.
2. With the fill bucket selected, go to the left-hand side of the screen and under **Tool Options**, change **Grow Selection** to 1 px (one pixel).
3. Using the fill bucket, erase the green screen.

That's it. Would you believe it, I found this out on accident. And, the development process is much better because of this.

### Pros
* **It's fast. Real fast**; this is a simple click away and it's gone. This makes massed production quick to shoot.
* **It's easy**; anyone can do this without any additional training.
* **Doesn't have artefacts**; because the fill bucket edges into erasing 1 extra pixel off of the focus, there is no green screen artefacting at all because there shouldn't be any.

### Cons
* **It's inaccurate**; this won't matter so much as long as you don't have anything thin on screen (like glasses, for example). However, if you do, this process might shave off more than you'd like.
* **It might not finish the job automatically**; sometimes in some tinier nooks, you may have to do method 1 manually. This is unavoidable in places like sharp corners or armpits.