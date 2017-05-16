These mods are so useful, I had to make a tutorial on them

# Quick Descriptions
* CompAbilityUser - Add abilities to Pawns that can be clicked on. ex. spells, jedi abilities
* CompActivatableEffect - Add items with effects that can be turned on/off. ex. activate lightsabers
* CompSlotLoadable - Add slots to things where slottables are put, to add effects. ex. gems


# CompAbilityUser

"RimWorld Pawn Component. This allows developers to create their own "verbs" that can be added to pawns as buttons. Spells with cooldowns? Check. Original credit goes to Cpt. Ohu for creating the original code. This was primarily extracted from the Warhammer 40k project with select changes. https://ludeon.com/forums/index.php?topic=28422.0"

> Github Location: [jecrell/CompAbilityUser](https://github.com/jecrell/CompAbilityUser)


# CompActivatableEffect

"RimWorld Equippable Component. This allows developers to create an object that can be activated and deactivated when either equipped or on the ground. This code also allows for second layer graphics when activated. (Jedi lightsabers? Check. Sword canes? Check)"

> Github Location: [jecrell/CompActivatableEffect](https://github.com/jecrell/CompActivatableEffect)


# CompSlotLoadable

"Allows modders to create slotted items that can be loaded with various items (ammo, crystals, Diablo style melee stat boosters, you name it)."

> Github Location: [jecrell/CompSlotLoadable](https://github.com/jecrell/CompSlotLoadable)

![A diagram of the major classes](https://github.com/roxxploxx/RimWorldModGuide/blob/master/src/CompSlotLoadable.png)
>NOTE: Currently this is weapon-oriented so don't try to add stats that don't fit in the StatCategoryDefOf.Weapon. I have a green light from jecrell to refactor this so stay tuned.


**&lt;MySlotDef&gt;** - (see SlotVampHeal above) - Your created slot.

**&lt;SlottedThing&gt;** - (see MeleeWeapon_SlottedKnife above) - Your created thing.

**&lt;SlotFiller&gt;** - (see MeleeWeapon_Gem above) - Your created thing that goes into a slot.

**SlotLoadableDef / SlotLoadable** - This ThingDef/Thing duo in XML is used to create a Slot that can be added to a SlottedThing and filled by a Slottable (i.e. the slottableThingdefs).

````
    <ThingDef Class="CompSlotLoadable.SlotLoadableDef">
        <defName>SlotVampHeal</defName>
        <thingClass>CompSlotLoadable.SlotLoadable</thingClass>
        <Label>vampiric</Label>
        <slottableThingDefs>
            <li>MeleeWeapon_Gem</li>
        </slottableThingDefs>
        <doesChangeStats>true</doesChangeStats>
    </ThingDef>
````

**CompProperties_SlotLoadable / CompSlotLoadable** - This component is added to a SlottedThing (MeleeWeapon_SlottedKnife below) and shows which slots are on the SlottedThing. Notice how MeleeWeapon_SlottedKnife has SlottableTestBase as a parent. Most weapons and apparel inherit from Thing and not ThingDef, which is required to have <comps> tags. So, you'll have to change your Thing hierarchy. 

````
<ThingDef ParentName="SlottableTestBase">
    <defName>MeleeWeapon_SlottedKnife</defName>
    <label>slotted knife</label>
    <description>A test of slots </description>
    <tickerType>Normal</tickerType>
    <comps>
        <li Class="CompSlotLoadable.CompProperties_SlotLoadable">
            <slots><li>SlotVampHeal</li></slots>
        </li>
    </comps>
</ThingDef>
````

**CompProperties_SlottedBonus / CompSlottedBonus** - Stores the bonuses of the Slottable item. When the Slottable is added to a Slot on a SlottedThing, the slotted bonuses will be added. 

> NOTE: in this example, the MoveSpeed and GlobalLearningFactor will not be used since they are not in the StatCategoryDefOf.Weapon. 

````
    <ThingDef ParentName="SlottableTestBase">
        <defName>MeleeWeapon_Gem</defName>
        <label>gem for slot</label>
        <description>A gem with stats.</description>
        <tickerType>Normal</tickerType>
        <comps>
            <li Class="CompSlotLoadable.CompProperties_SlottedBonus">
                <statModifiers>
                    <MoveSpeed>2.0</MoveSpeed>
                    <GlobalLearningFactor>1.5</GlobalLearningFactor>
                </statModifiers>
                <vampiricHealthChance>
                    <chance>1.0</chance>
                    <woundLimit>7</woundLimit>
                </vampiricHealthChance>
            </li>
        </comps>
    </ThingDef>
````



