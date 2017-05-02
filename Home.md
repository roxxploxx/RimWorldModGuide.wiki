# Welcome

This guide will assist people trying to mod RimWorld, especially those doing more advanced modding. There are many guides out there but with spotting coverage of topics (from thin to outstanding) or at different technical levels. Modding is a great way to play RimWorld and to customize it to your needs and joys! Have fun.

* [[Getting Started at Modding]]
* [[Key Points of Understanding]]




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