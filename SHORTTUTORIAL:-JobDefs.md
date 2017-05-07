
## From user "Walking Problems" on Discord

creating a new jobdef (or interactiondef, etc...)

can create a totally new jobdefof and just create that jobdef under it

forexample:
````
using System;
using Verse;

namespace RimWorld
{
    [DefOf]
    public static class SallyJobDefOf
    {
        public static JobDef Pleasure;
    }
}
````
but remember to create the jobdef's xml thats residing in the JobDefs folder

````
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

  <JobDef>
    <defName>Pleasure</defName>
    <driverClass>JobDriver_Pleasure</driverClass>
    <reportString>pleasuring TargetA.</reportString>
  </JobDef>
  
</Defs>
````