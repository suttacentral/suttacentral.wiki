**Source files:**

original_two_letters.svg: https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/original_two_letters.svg

original_three_letters.svg: https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/original_three_letters.svg

**Progam used:**

[InkScape](https://inkscape.org/en/), free, open source for Windows, Mac OS X and Linux.

**Screenshots version:**

1. Open one of the source file then select: Object > Objects (to show right navigation bar)
![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_82.png)
    
![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_83.png)

2. For amend text inside the speech bubble icon we have to select Text objects (F8) and click on text inside icon (before click, cursor should change to "text" cursor)

![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_84.png)

3. When we have properly text, select "text" layer from navigation menu at the right side, then: Path > Object to path (right now we are changing font for vector shape). At the navigation menu we will see small change. Layer with font will change to the three separate layers, each contain one letter as vector shape.

![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_85.png)

![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_86.png)

4. Now select one of those three layers and select also layer named "shape", both of them should be selected, then click: Path > Difference (this will "cut" shape of element in element which is below). Repeat this sequence for all letters.

![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_87.png)

![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_88.png)      

![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_89****.png)
 

5. It will create a bubble speech icon with "cut" shape of letters. Save file as "**Optimized SVG**", it's the lowest weight.

**Optimization:**
https://jakearchibald.github.io/svgomg/

**Implementation:**

* Open img/sc-language-icons.html
* Open SVG icon (for example in sublime)
* Remove line with: <?xml version" (not needed if before icon was optimized)
* Remove line with: <!-- Created with Inkscape (http://www.inkscape.org/) --> (not needed if before icon was optimized)
* Change `<svg` and `</svg>` to: `<g id="XX"` and `</g>`
 
![](https://github.com/suttacentral/suttacentral-data/blob/master/svgimages/Screenshot_90.png)
