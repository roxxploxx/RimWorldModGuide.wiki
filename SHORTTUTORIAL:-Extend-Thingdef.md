So you want to be able to add new tags to <ThingDef> when you're defining a new Thing?


1. In code, create a new class (ex. "AThingDef") in your namespace (ex. "A") that inherits from ThingDef.
2. In code, add an attribute to this class (ex. "public int A = 1;").
3. In XML, create a new Thing (ex. "AThing") using the above ThingDef (ex. "AThingDef").
4. In XML, set the value of that attribute (ex. "<A>2</A>").
5. In code, when referencing your attribute on the def, cast the def appropriately (ex. " int localA = ((AThingDef)this.def.A).A;").

## C# Example
    [StaticConstructorOnStartup]
    public class AThingDef: Verse.ThingDef { public int A = 1; }

## XML Example
    <ThingDef Class="A.AThingDef">
        ...
        <thingClass>A.AThing</thingClass>
        <A>2</A>
        ...
    </ThingDef>





Properties



## External Refs
* [forum link](https://ludeon.com/forums/index.php?topic=9121.0)
* [forum link](https://ludeon.com/forums/index.php?topic=3046.0)
