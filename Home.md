# Roxxploxx Modding Guide - Welcome!

> Where RimWorld modders come to get started... or not, I mean I dunno. There might be something useful around here...

This guide will assist people trying to mod RimWorld, especially those doing more advanced modding. There are many guides out there but with spotty coverage of topics (from thin to outstanding) or at different technical levels. I will try to focus on high-level understanding and approaches to deeper understanding over step-by-step instruction. 

Modding is a great way to play RimWorld and to customize it to your needs and joys! Have fun.

* [[Getting Started at Modding]]
* [[Key Points of Understanding]]
* [[Development Gotchas]]
* [Short Tutorials](https://github.com/roxxploxx/RimWorldModGuide/wiki#short-tutorials)

NOTE: I love feedback, so find me on Discord : Roxxploxx.


## Basics of Modding
### Approaches
* **Easy:** Create XML to apply existing functionality in new ways to make new things
* **Easy if can code:** Create a C# class to make new things. These c# classes can be used in XML ThingDefs.
* **Harder:** Extend Rimwork and use [Harmony in HugsLib](https://ludeon.com/forums/index.php?topic=28066.0) to modify existing code to do brand new things. 

### So you want to...
* **Add a new Thing to RimWorld** - Add a new ThingDef in XML
  * **Add a new Thing to RimWorld, like an existing one** - Read the Core XML and use one if the abstract XML definitions as a Parent. You'll inherit it's properties.
  * **Add a new building or plant** - As above, but make sure the category tag is set so your building tag gets used.
* **Create new functionality** - If it doesn't exist, create a C# class to do it.
  * **Create new functionality of a Thing in RimWorld** - Create C# object and a ThingDef that uses it with &lt;thingClass&gt; pointing to MyNamespace.MyNewClass.
  * **Add new data to a Thing in RimWorld** - Create a new ThingDef class and use that in your XML as 'Class="YourThingDef"'
* **Alter the RimWorld code** - See [HugsLib and Harmony](https://ludeon.com/forums/index.php?topic=28066.0) to insert patches.


## Short Tutorials

These tutorials are meant to get you up and running with the topics. They are not comprehensive but after going through them, you should be able to figure the rest of it out. Basically, this is what I needed to know before I could do anything useful on this topic...

### Basics and Good-To-Knows
* [[Mac Modding HowTo | SHORTTUTORIAL: Mac Modding HowTo]] - I use a Mac, you can too. 
* [[Things and ThingDef and Components | SHORTTUTORIAL: Things and ThingDef and Components]] - How are objects/classes/comps handled?  
* [[Extend Thingdef | SHORTTUTORIAL: Extend Thingdef]] - When you want to add new tags/attributes to an XML description.
* [[Make a Component | SHORTTUTORIAL: Make a Component]] - Make a useful, reusable, nugget of functionality.
* [[Facilities | SHORTTUTORIAL: Facilities]] - Facilities link furniture and other items together. ex. lamp and power
* [Color Mask Guide](https://github.com/seraphile/rimshare/wiki/Colouring-in-Images) **[external link - by Sera]** - How RimWorld colors your images


### More In-Depth
* [[ExtendedThings | SHORTTUTORIAL: ExtendedThings]] - Extend anything with Component-like functionality.
* [[JobDefs | SHORTTUTORIAL: JobDefs]] - a bit about creating them
* [[User Interface | SHORTTUTORIAL: UserInterface]] - **in progress** a tutorial on modding the GUI system of RimWorld
  * [[Add A Tab | SHORTTUTORIAL: Add A Tab]] - add a tab that displays when a Thing is selected. ex. on a Pawn, they are 'Character', 'Gear', 'Social', etc.
  * [[Widgets | SHORTTUTORIAL: Widgets]] - how to build UIs with RimWorld's Widgets (hint, use Cards!)
* **Add Abilities to Pawns** - Jecrell has done some great work putting these drop-in DLLs together for us
  * [[CompSlotLoadable | SHORTUTORIAL: CompSlotLoadable]] - add slots to items (i.e. gems, ammo, etc.)
  * [[CompAbilityUser | SHORTUTORIAL: CompAbilityUser]] - Add abilities to Pawns that can be clicked on. ex. spells, jedi abilities
  * [[CompActivatableEffect | SHORTTUTORIAL: CompActivableEffect]]- Add items with effects that can be turned on/off. ex. activate lightsabers
* [[WorldComponent and GameComponent | SHORTTUTORIAL: WorldComponent and GameComponent]] - **in progress** Add map behaviors.


### Advanced Topics
* [DefPatches](https://gist.github.com/Zhentar/4a1b71cea45b9337f70b30a21d868782) **[external link - by Zhentar]** - Modify existing items with XSLT translations in A17
* [[Harmony | SHORTTUTORIAL: Harmony]] - Using harmony for non-destructive detouring of code... i.e. modify existing RimWorld code.