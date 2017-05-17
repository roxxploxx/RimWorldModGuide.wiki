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
> Github Location: [roxxploxx/CompSlotLoadable](https://github.com/roxxploxx/CompSlotLoadable)
> NOTE: This guide is on the roxxploxx fork, which will probably be incorporated into jecrell's soon.

![A diagram of the major classes](https://github.com/roxxploxx/RimWorldModGuide/blob/master/src/CompSlotLoadable.png)
>NOTE: Currently this is weapon-oriented so don't try to add stats that don't fit in the StatCategoryDefOf.Weapon. I have a green light from jecrell to refactor this so stay tuned.


**&lt;MySlotDef&gt;** - (see SlotWarriorGem) - Your created slot.

**&lt;SlottedThing&gt;** - (see MeleeWeapon_Knife_Warrior_Slot) - Your created thing.

**&lt;SlotFiller&gt;** - (see MeleeWeapon_Gem_Berserker) - Your created thing that goes into a slot.

**SlotLoadableDef / SlotLoadable** - This ThingDef/Thing duo in XML is used to create a Slot that can be added to a SlottedThing and filled by a Slottable (i.e. the slottableThingdefs).

````
    <ThingDef Class="CompSlotLoadable.SlotLoadableDef">
        <defName>SlotWarriorGem</defName>
        <thingClass>CompSlotLoadable.SlotLoadable</thingClass>
        <Label>Warrior Gem</Label>
        <description>A fierce looking slot that is capible of holding warrior gems.</description>
        <slottableThingDefs>
            <li>MeleeWeapon_Gem_Berserker</li>
        </slottableThingDefs>
        <doesChangeStats>true</doesChangeStats>
    </ThingDef>
````

**CompProperties_SlotLoadable / CompSlotLoadable** - This component is added to a SlottedThing (MeleeWeapon_Knife_Warrior_Slot below) and shows which slots are on the SlottedThing. Notice how MeleeWeapon_Knife_Warrior_Slot has SlottableTestBase as a parent. Most weapons and apparel inherit from Thing and not ThingDef, which is required to have <comps> tags. So, you'll have to change your Thing hierarchy. 

````
    <ThingDef ParentName="SlottableTestBase">
        <defName>MeleeWeapon_Knife_Warrior_Slotted</defName>
        <label>slotted warrior knife ababababababaababababababa</label>
        <description>A knife with a slot in it for warrior gems.</description>
        <tickerType>Normal</tickerType>
        <comps>
            <li Class="CompSlotLoadable.CompProperties_SlotLoadable">
                <slots>
                    <li>SlotWarriorGem</li>
                </slots>
            </li>
        </comps>
    </ThingDef>
````

**CompProperties_SlottedBonus / CompSlottedBonus** - Stores the bonuses of the Slottable item. When the Slottable is added to a Slot on a SlottedThing, the slotted bonuses will be added. 

> NOTE: this example will not work in jecrell's current code for MoveSpeed and GlobalLearningFactor 

````
    <ThingDef ParentName="SlottableTestBase">
        <defName>MeleeWeapon_Gem_Berserker</defName>
        <label>warrior berserker gem ababababababababababa</label>
        <description>A gem that heals, increases movement and does damage.</description>
        <tickerType>Normal</tickerType>
        <comps>
            <li Class="CompSlotLoadable.CompProperties_SlottedBonus">
                <statModifiers>
                    <MoveSpeed>10.00</MoveSpeed>
                    <MeleeWeapon_DamageAmount>10</MeleeWeapon_DamageAmount>
                </statModifiers>
                <defensiveHealChance>
                    <chance>1.0</chance>
                    <woundLimit>7</woundLimit>
                </defensiveHealChance>
            </li>
        </comps>
    </ThingDef>
````


