Well, any mod **needs** a character, and well, I'm going to teach you how to do that.

First, go to (mod name)/assets/preload/data/
Open characterList.txt and add your character name to it.
Then open customCharList.txt and add your character name to it.

Now go to (mod name)/assets/shared/images/characters
Now go and add your character to it (Png and XML)

Now open up your XML file
Make sure the left animation is left
so if it is coolLeft, then change it to left.
Same for right, up, and down.

_should_ look like this
```
<?xml version="1.0" encoding="utf-8"?>
<TextureAtlas imagePath="(char image name).png">
	<!-- Created with Adobe Animate version 19.2.1.408 -->
	<!-- http://www.adobe.com/products/animate.html -->
	<SubTexture name="down0000" x="0" y="0" width="574" height="681" frameX="0" frameY="-25" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0001" x="0" y="0" width="574" height="681" frameX="0" frameY="-25" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0002" x="614" y="0" width="570" height="697" frameX="-2" frameY="-9" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0003" x="614" y="0" width="570" height="697" frameX="-2" frameY="-9" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0004" x="1224" y="0" width="568" height="705" frameX="-4" frameY="-1" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0005" x="1224" y="0" width="568" height="705" frameX="-4" frameY="-1" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0006" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0007" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0008" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0009" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0010" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0011" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0012" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0013" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="down0014" x="1832" y="0" width="570" height="706" frameX="-4" frameY="0" frameWidth="574" frameHeight="706"/>
	<SubTexture name="idle0000" x="2442" y="0" width="492" height="795" frameX="0" frameY="-15" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0001" x="2442" y="0" width="492" height="795" frameX="0" frameY="-15" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0002" x="2974" y="0" width="493" height="789" frameX="0" frameY="-21" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0003" x="2974" y="0" width="493" height="789" frameX="0" frameY="-21" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0004" x="3507" y="0" width="493" height="793" frameX="0" frameY="-17" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0005" x="3507" y="0" width="493" height="793" frameX="0" frameY="-17" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0006" x="0" y="835" width="493" height="794" frameX="0" frameY="-16" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0007" x="533" y="835" width="489" height="806" frameX="0" frameY="-4" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0008" x="533" y="835" width="489" height="806" frameX="0" frameY="-4" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0009" x="533" y="835" width="489" height="806" frameX="0" frameY="-4" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0010" x="1062" y="835" width="490" height="806" frameX="0" frameY="-4" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0011" x="1062" y="835" width="490" height="806" frameX="0" frameY="-4" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0012" x="1062" y="835" width="490" height="806" frameX="0" frameY="-4" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0013" x="1592" y="835" width="496" height="807" frameX="0" frameY="-3" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0014" x="1592" y="835" width="496" height="807" frameX="0" frameY="-3" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0015" x="2128" y="835" width="496" height="792" frameX="0" frameY="-18" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0016" x="2128" y="835" width="496" height="792" frameX="0" frameY="-18" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0017" x="2664" y="835" width="500" height="793" frameX="0" frameY="-17" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0018" x="2664" y="835" width="500" height="793" frameX="0" frameY="-17" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0019" x="3204" y="835" width="502" height="805" frameX="0" frameY="-5" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0020" x="3204" y="835" width="502" height="805" frameX="0" frameY="-5" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0021" x="0" y="1682" width="501" height="805" frameX="0" frameY="-5" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0022" x="541" y="1682" width="498" height="810" frameX="0" frameY="0" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0023" x="541" y="1682" width="498" height="810" frameX="0" frameY="0" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0024" x="541" y="1682" width="498" height="810" frameX="0" frameY="0" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0025" x="1079" y="1682" width="499" height="809" frameX="0" frameY="-1" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0026" x="1079" y="1682" width="499" height="809" frameX="0" frameY="-1" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0027" x="1079" y="1682" width="499" height="809" frameX="0" frameY="-1" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0028" x="1618" y="1682" width="496" height="807" frameX="0" frameY="-3" frameWidth="502" frameHeight="810"/>
	<SubTexture name="idle0029" x="1618" y="1682" width="496" height="807" frameX="0" frameY="-3" frameWidth="502" frameHeight="810"/>
	<SubTexture name="left0000" x="2154" y="1682" width="501" height="797" frameX="0" frameY="-4" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0001" x="2154" y="1682" width="501" height="797" frameX="0" frameY="-4" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0002" x="2695" y="1682" width="498" height="800" frameX="0" frameY="-1" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0003" x="2695" y="1682" width="498" height="800" frameX="0" frameY="-1" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0004" x="3233" y="1682" width="497" height="801" frameX="0" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0005" x="3233" y="1682" width="497" height="801" frameX="0" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0006" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0007" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0008" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0009" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0010" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0011" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0012" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0013" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="left0014" x="0" y="2532" width="499" height="801" frameX="-1" frameY="0" frameWidth="501" frameHeight="801"/>
	<SubTexture name="right0000" x="539" y="2532" width="430" height="779" frameX="-1" frameY="0" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0001" x="539" y="2532" width="430" height="779" frameX="-1" frameY="0" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0002" x="1009" y="2532" width="428" height="772" frameX="-1" frameY="-7" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0003" x="1009" y="2532" width="428" height="772" frameX="-1" frameY="-7" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0004" x="1477" y="2532" width="427" height="774" frameX="0" frameY="-5" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0005" x="1477" y="2532" width="427" height="774" frameX="0" frameY="-5" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0006" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0007" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0008" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0009" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0010" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0011" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0012" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0013" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="right0014" x="1944" y="2532" width="425" height="775" frameX="0" frameY="-4" frameWidth="431" frameHeight="779"/>
	<SubTexture name="up0000" x="2409" y="2532" width="506" height="841" frameX="0" frameY="-3" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0001" x="2409" y="2532" width="506" height="841" frameX="0" frameY="-3" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0002" x="2955" y="2532" width="506" height="844" frameX="0" frameY="0" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0003" x="2955" y="2532" width="506" height="844" frameX="0" frameY="0" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0004" x="3501" y="2532" width="506" height="841" frameX="0" frameY="-5" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0005" x="3501" y="2532" width="506" height="841" frameX="0" frameY="-5" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0006" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0007" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0008" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0009" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0010" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0011" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0012" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0013" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
	<SubTexture name="up0014" x="0" y="3416" width="506" height="839" frameX="0" frameY="-7" frameWidth="506" frameHeight="846"/>
</TextureAtlas>
```

Now open up the game, then go to a random song and press 7. Now go to the song tab and go to where it says dad, click it. Then find your character.
Well, press enter and see your character in the game! Now if the offset is weird, you can't do anything. There is no feature to offset the character.
So sorry about that.
Also, no images because it is a pain to add the images.
