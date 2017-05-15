The RimWorld system of drawing the user interface is a stateful approach where global configuration options are specified and then the widgets themselves are defined, using those options. Most of this occurs in the Widget class and are drawn on Window objects, with Dialogs being a type of Window, generally used as small displays and not intended as they main focus for the user's task. Tabs sit on Dialogs.

# Things of the GUI
* WindowStack - Tracks the open windows. Top most is shown and newly created windows are added to it. This includes Dialogs.
* Page - a full screen UI
* Window - opens over the game window, generally used for large interaction
  * Dialog - like Window, but a small window of text or simple interaction during play
    * Tabs - added to Dialogs for opening other Dialogs (ex. 'Character' tab when you have selected a Pawn)
  * FloatMenu
    * FloatMenuOption
  * Drawer - ex. MainMenuDrawer - holds windows

* Widget - graphical interface widgets. ex. button, label, etc.
* Gizmo - a things shown at the bottom when something is selected. ex. 'Draft', 'Cancel', 'Harvest', 'Activate Lightsaber' 
  * GizmoGridDrawer - the thing that holds Gizmos at the bottom
  * InspectGizmoGrid.cs
  
* Command - a Gizmo - 
  * Designator - adds function to a Gizmo or UI element
  * Command_Action - used to do something when a Gizmo is clicked

# WindowStack

Here are some example uses:

    Find.WindowStack.Add(new Dialog_DebugSettingsMenu());
    Find.WindowStack.Add(new Dialog_NamePlayerFactionAndBase(factionBase));

Here is from the CharacterCardUtility class. This code creates the icon, tooltip and dialog window to open if the icon is clicked. The first thing it does is create rect7 (30x30 pixels) which stores the icon, and sizes it based upon the CharacterCardUtility window that it fits in (-85 pixels from it's right edge). When creating the button, if the button is active, create the Dialog just in case. Then when the button is clicked, the Dialog opens:

    Rect rect7 = new Rect(CharacterCardUtility.PawnCardSize.x - 85f, 0f, 30f, 30f);
    TooltipHandler.TipRegion(rect7, new TipSignal("RenameColonist".Translate()));
    if (Widgets.ButtonImage(rect7, TexButton.Rename)) 
    {
        Find.WindowStack.Add(new Dialog_ChangeNameTriple(pawn));
    }



* RimWorld/Dialog_ManageAreas.cs
This is the little button that changes where a Pawn or animal is allowed to go. Ex. Area 1, Area 2, etc. When not 


# Unity Links

https://docs.unity3d.com/ScriptReference/GUI.html
https://docs.unity3d.com/ScriptReference/Gizmos.html


# MainTabWindows

Ok, that bar of tabs at the bottom of the screen when you play... Architect, Work, Restrict,... well, that is drawn by the MainTabWindow and its child classes MainTabWindow_Architect, MainTabWindow_Work, etc. One interesting class though is the MainTabWindow_Inspect, which uses InspectGizmoGrid and GizmoGridDrawer to draw the Gizmos of the selected object(s) on the main world map. Nifty eh?

![MainTabWindow and how it draws itself and the selected item.](https://github.com/roxxploxx/RimWorldModGuide/blob/master/src/MainTabs.png?raw=true)
