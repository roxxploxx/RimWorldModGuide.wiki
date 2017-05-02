
### Basics of Modding Approaches
* Create XML to apply existing functionality in new ways to make new things
* Create a C# class to make new functionality, which can be applied in XML to ThingDefs.
* Use Code Injection to modify existing code to do things. This is tedious and not covered here but check out the great work of the [HugsLib people](https://ludeon.com/forums/index.php?topic=28066.0) NOTE: If you use code injection, you can screw up other mods, making your mod incompatible with others. 

### XML Key Points
* Read the Core XML files and other mod XML files to learn. That's it. Nothing better.
* Ok, other approach. Find a ThingDef similar to what you want and modify it.

### C# Key Points
* "Verse.Thing" (**Thing** hereafter) is the base of every class. So, "RimWorld.Plant" inherits from it.
* **Thing** is instantiated in RimWorld to create an object.
* **Thing** contains a "def" of "Verse.ThingDef".
* "Verse.ThingDef" (**ThingDef** hereafter) is populated by the XML files and used to create a Thing.
* **Thing** is created by `ThingMaker.MakeThing(ThingDef def, ThingDef Stuff = null)`. Generally, it creates a new Thing from the `ThingDef def`, sets newly created `Thing`'s def to `ThingDef`, and sets the stuff the new Thing is made of to Stuff. Some items need stuff (ex. steel weapons, granite walls, etc.).
* If you make a new c# class and want it to be on a ThingDef in your XML, set the '&lt;thingClass&gt;' to namespace.classname.

### Ticks and Time
* A tick is 1/60th of a second so 60 ticks per second (see [Wiki-Time](http://rimworldwiki.com/wiki/Time)).
* Ticks come in normal, long and rare intervals. So, callback on Things are Tick(), TickLong() and TickRare() (comps have similar methods). A rare interval is 250 normal ticks and a long interval is 2000 normal ticks. Basically, this means things like plants don't bog the game down calling updates. For your c#, use the longest time possible to optimize the game experience.