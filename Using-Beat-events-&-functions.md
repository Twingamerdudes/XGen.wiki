So you want to use beat events, well, it's easy!
Go to (mod name)/assets/data/(songname).
Then make a txt file called beatEvent.txt
Then open it up.

Now, what do you we do now?
So we have to _format it_
So here is how to do a beat event:

(beat, ex. 1) (command) (parms);
Ex. 1 drain = 0.02
This will set the drain effect to 0.02.

**Beat events only work in the source (that means, you have to compile the source with the beat events in it for it to work)**

Here are all of the commands:
 ```
 drain = (value) - Sets the drain effect to a value

 health -= (value) - Subtracts the health

 health += (value) - Adds to the health

 healthcheck - Sets healthcheck to true

 !healthcheck - Sets healthcheck to false

 hideArrows - Hides the arrows

 showArrows - Shows the arrows

 bf.die - Kills the player
```
Well, that's it, you just created your first beat event(I think, could be your 1000th try).