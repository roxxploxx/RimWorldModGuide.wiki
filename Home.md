# Welcome

This guide will assist people trying to mod RimWorld. There are many guides out there but with spotting coverage of topics (from thin to outstanding) or at different technical levels. Modding is a great way to play RimWorld and to customize it to your needs and joys! Have fun.


# Step 1: Search for a Mod Already Doing What You Want

Seriously, there are so many mods, there is generally one, probably of high quality, doing what you want it to. 

* Search [Steam's Workshop](https://steamcommunity.com/workshop/about/?appid=294100). These have ready to go and managed by Steam mods. Click to use them.
* Check the [RimWorld Mod Forum](https://ludeon.com/forums/index.php?board=12.0)
* Use [Google](http://google.com) because it works.  

# Step 2: Other Info On Modding

* [RimWorld Wiki - Modding](http://rimworldwiki.com/wiki/Modding)
* [RimWorld Wiki - Modding Tutorials](http://rimworldwiki.com/wiki/Modding_Tutorials)
* [RimWorld Forum - Modding Help](https://ludeon.com/forums/index.php?board=14.0)


# Step 3: One Time Reads

* [RimWorld Wiki - XML file structure and loading](http://rimworldwiki.com/wiki/Modding_Tutorials/XML_file_structure)
* [RimWorld Wiki - Testing](http://rimworldwiki.com/wiki/Modding_Tutorials/Testing_mods)

# Step 3: Useful Links, Reference Constantly

* [Wiki - Folder Structure](http://rimworldwiki.com/wiki/Modding_Tutorials/Folder_structure)




# Topics Covered Here

* [Directory Information]()
* [Mac Modding HowTo]()


# Listed Notes of Interest

* "Verse.Thing" (**Thing** hereafter) is the base of every class. So, "RimWorld.Plant" inherits from it.
* **Thing** is instantiated in RimWorld to create an object.
* **Thing** contains a "def" of "Verse.ThingDef".
* "Verse.ThingDef" (**ThingDef** hereafter) is populated by the XML files and used to create a Thing.
* **Thing** is created by `ThingMaker.MakeThing(ThingDef def, ThingDef Stuff = null)`. Generally, it creates a new Thing from the `ThingDef def`, sets newly created `Thing`'s def to `ThingDef`, and sets the stuff the new Thing is made of to Stuff. Some items need stuff (ex. steel weapons, granite walls, etc.).

ThingMaker

# Defined

* ThingComp
* Comp
* Property
* Facilities
* ex. Plant, Building
* Thing
ThingDef -> BuildableDef
ThingClass
Utility


## Short Tutorials
* [[Extend Thingdef | SHORTTUTORIAL: Extend Thingdef]] - When you want to add new tags/attributes to an XML description.
* [[Things and ThingDef | SHORTTUTORIAL: Things and ThingDef]] - How are objects/classes/comps handled?  