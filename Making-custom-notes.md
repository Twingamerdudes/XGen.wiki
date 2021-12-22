# Making custom notes
Ever wanted a custom note but did not know how to add one. Well here is how.
## Making the note exist
1. Add your note assets to (mod name)/assets/shared/images
**Make sure that the XML file has the animations named correctly.**
So the animation for the left arrow should be purple (there are also 0's and some numbers at the end of it but don't touch that.)
also, make sure there is a _assets after the file name but before the .png/XML (do it for png and XML files).

This is how the XML file **should** look like.
![XML file](https://imagizer.imageshack.com/img923/570/0WQkUv.jpg)

Now go to (mod name)/assets/data/custom_notes
Open up notesList and add your note name there.
**IT MUST BE THE EXACT SAME AS THE NOTE TEXTURE NAMES (in capitalization and not including _assets.**

This is what is _should_ look like
![The notesList file](https://imagizer.imageshack.com/img923/4395/JtwHsM.png)

Now create a folder with your note name (The same as the one you put in the notesList file).

Now create a file called (note name)-settings.
So there is only one setting so far so here it is.

No Miss - Can have a true are false value (make sure you just put true or false and that it is on the first line of the txt file).

No Miss makes it so will it miss the note if you don't press (you usually set it to true if it is a death note).

_should_ look like this
![(note name)-Settings file](https://imagizer.imageshack.com/img924/9098/9JlbSZ.png)

Now you can add your note and play around with it, **But**, it does nothing. So let's add functionality to the note.
## Making the note have a purpose
so if you closed file explorer, go to (mod name)/assets/data/custom_notes/(note name). 
Now add a note-(pressed or missed).

-pressed means it happens when the note is pressed while -missed means when the note is missed.
Open it up.
Now, making the functions for custom notes is just like for beat events (besides the number at the beginning). So the functions are the same.
If you want to find them, go [here](https://github.com/Twingamerdudes/XGen/wiki/Using-Beat-events-&-functions).

Here is the code for a must-hit note:
`bf.die`

Filename for a must hit note: `(note name)-missed`

Well now, you got a custom note, noice.