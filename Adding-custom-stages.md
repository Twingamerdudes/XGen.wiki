Well, you want to have a stage for an epic mod your making, you're in luck because I'm teaching you how to do that.

Go to (mod name)\assets\preload\data\stages
Add your stage name to stageList.txt

Then make a folder and rename it to your stage name.
Now add a txt file inside the folder called (stage name).txt

Well, time to make your stage, I will give you functions for them below

```
camZoom: (value)    -Sets the cam zoom to a certain value
add: (sprite name), x, y       -Creates a sprite
scrollFactor: x, y      -Sets scroll factor for an object you just created (put it below the add: function)
GraphicSize: (size)     -Sets the graphics size of the object (Put below the scrollFactor function)
```

_should_ look like this (I will be recreating the bopeebo stage)
```
camZoom: 0.9
add: stageback, -600, -200
scrollFactor: 0.9, 0.9
add: stagefront, -650, 600
scrollFactor: 0.9, 0.9
GraphicSize: 2816
add: stagecurtains, -500, -300
scrollFactor: 1.3, 1.3
GraphicSize: 2304
```

Welp, you just created a stage! Great job.