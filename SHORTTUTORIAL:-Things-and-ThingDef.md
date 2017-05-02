# Confused?
If you are not confused about how Thing and ThingDef and CompProperties and ThingComp and ThingWithComps and Def and comps and def and so on, you haven't thought about this enough. It's confusing and only after a good bit of time did it mesh for me. If you understand this diagram, you can figure most everything out in Modding.


![ThingDef and Thing Diagram](https://github.com/roxxploxx/RimWorldModGuide/blob/master/RimWorldThings.png)

# Bite Sized Chunks
* The trick is that RimWorld stores the XML in ThingDef and then creates Thing (or ThingWithComps) as instances of the XML. It is akin to Classes(ThingDef) and Objects(Thing/ThingWithComps).
* This same pattern applies to CompProperties and ThingComp, where ThingComps are created from a CompProperties which is referenced in the future as props.

* The ExposeData method is used to copy data from a ThingDef to a Thing from XML or from a save file.
* The PostExposeData method is used to copy data from CompProperties to ThingComp.
* For your classes, create methods and local data on the Thing, ThingWithComp and ThingComp classes. Data to be treated as constant is referenced by "this.def" in Things and "this.props" in ThingComps.