# Welcome

This guide will assist people trying to mod RimWorld. There are many guides out there but with spotting coverage of topics (from thin to outstanding) or at different technical levels. Modding is a great way to play RimWorld and to customize it to your needs and joys! Have fun.


## Step 1: Search for a Mod Already Doing What You Want

Seriously, there are so many mods, there is generally one, probably of high quality, doing what you want it to. 

* Search [Steam's Workshop](https://steamcommunity.com/workshop/about/?appid=294100). These have ready to go and managed by Steam mods. Click to use them.
* Check the [RimWorld Mod Forum](https://ludeon.com/forums/index.php?board=12.0)
* Use [Google](http://google.com) because it works.  

## Step 2: Other Info On Modding

* [RimWorld Wiki - Modding](http://rimworldwiki.com/wiki/Modding)
* [RimWorld Wiki - Modding Tutorials](http://rimworldwiki.com/wiki/Modding_Tutorials)
* [RimWorld Forum - Modding Help](https://ludeon.com/forums/index.php?board=14.0)


## Step 3: One Time Reads

* [RimWorld Wiki - XML file structure and loading](http://rimworldwiki.com/wiki/Modding_Tutorials/XML_file_structure)
* [RimWorld Wiki - Testing](http://rimworldwiki.com/wiki/Modding_Tutorials/Testing_mods)

## Step 3: Useful Links, Reference Constantly

* [Wiki - Folder Structure](http://rimworldwiki.com/wiki/Modding_Tutorials/Folder_structure)


## Key Points to Understand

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

## So you want to...
* Add a new Thing to RimWorld - Add a new ThingDef in XML
* Add a new Thing to RimWorld, like an existing one - Read the Core XML and use an abstract XML def as a Parent
* Add a new building or plant - make sure the category tag is set
* Create new functionality of a Thing in RimWorld - Create c# object and a ThingDef that uses it
* Add new data to a Thing in RimWorld - Create a new ThingDef class and use that in your XML as 'Class="YourThingDef"'

## Gotchas - Or, Why is this happening?
* The Tick callback isn't working - Make sure your XML definition has a tickerType tag
* I added a new class inheriting from ThingDef (ex. XThingDef) but it isn't showing up in the developer tools when I go to place it. - In XML, don't define it as "&lt;XThingDef&gt;" but as "&lt;ThingDef Class='NAMESPACE.XThingDef'&gt;".

## Short Tutorials
* [Directory Information]()
* [Mac Modding HowTo]()
* [[Things and ThingDef | SHORTTUTORIAL: Things and ThingDef]] - How are objects/classes/comps handled?  
* [[Extend Thingdef | SHORTTUTORIAL: Extend Thingdef]] - When you want to add new tags/attributes to an XML description.