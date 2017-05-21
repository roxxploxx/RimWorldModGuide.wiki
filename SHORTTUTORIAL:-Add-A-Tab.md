# !In Progress!

An Tab (an ITab to be precise) is a small button element that adorns the top of a selected item's display (FYI, this is the MainTabWindow_Inspect class). When a Pawn is selected, the ITabs are "Social", "Gear", "Character", etc. 

![ITabs adorn the tops of the MainTabWindow_Inspect](https://github.com/roxxploxx/RimWorldModGuide/blob/master/src/PawnSelected.png)

# Create an ITab

If you want to create your own Tabs to display when your created thing `X` is selected, follow these three steps:

* Create the ITab_X 
* Create the XCardUtility - to draw the UI elements
* Add the ITab to your ThingDef


## Create the ITab_X

ITabs are the framework where UI elements are placed. RimWorld calls the things on the ITab Cards. So, you need an ITab_X (where X is FireHose if you are making a tab to show when fire hoses are selected) and on that you'll place a Card.

````csharp
using RimWorld;
using System;
using UnityEngine;
using Verse;

namespace MyNamespace
{
    public class ITab_X: ITab
    {
        // useful if you have criteria to show/hide this per Thing
        public override bool IsVisible
        {
            get
            {
                if ( <your test> ) { return true; }
                else return false;
            }
        }

        public ITab_X()
        {
            Vector2 offsets= Vector2(17f,17f);
            this.size = XCardUtility.CardSize + offsets;
            this.labelKey = "MyNamespace_TabX";  // used to get the Tab's label
        }

        // Draw the Tab with the Card class
        protected override void FillTab()
        {
            // Get the Thing selected by the cursor
            ThingWithComps selected = Find.Selector.SingleSelectedThing as ThingWithComps;
            Rect rect = new Rect(17f, 17f, WornAtCardUtility.CardSize.x, WornAtCardUtility.CardSize.y);
            WornAtCardUtility.DrawCard(rect, selected);
        }
    }
}
````

## Create the XCardUtility

The XCardUtility class is a class that draws the content of the Tab. It uses all the UI elements of the Widget class.

````csharp
using RimWorld;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using UnityEngine;
using Verse;

namespace MyNamespace
{
    public class WornAtCardUtility
    {
        public static Vector2 CardSize = new Vector2(395f, 536f); // set the card's size
        
        public static void DrawCard(Rect rect, ThingWithComps wornAtThing )
        {
            GUI.BeginGroup();
            ... draw ...
            GUI.EndGroup();
        }
    }
}
````


## Add the ITab to your ThingDef

Add this line to your XML definition of your thing in RimWorld. This adds the ITab to the ThingDef.

````xml
<inspectorTabs>
    <li>MyNamespace.ITab_X</li>
</inspectorTabs>
````