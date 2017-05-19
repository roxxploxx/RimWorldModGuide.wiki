These mods are so useful, I had to make a tutorial on them

# Quick Descriptions
* CompAbilityUser - Add abilities to Pawns that can be clicked on. ex. spells, jedi abilities
* CompActivatableEffect - Add items with effects that can be turned on/off. ex. activate lightsabers
* CompSlotLoadable - Add slots to things where slottables are put, to add effects. ex. gems


# CompAbilityUser - !!!In Progress!!!

"RimWorld Pawn Component. This allows developers to create their own "verbs" that can be added to pawns as buttons. Spells with cooldowns? Check. Original credit goes to Cpt. Ohu for creating the original code. This was primarily extracted from the Warhammer 40k project with select changes. https://ludeon.com/forums/index.php?topic=28422.0"

> Github Location: [jecrell/CompAbilityUser](https://github.com/jecrell/CompAbilityUser)

> Github Location: [roxxploxx/CompAbilityUser](https://github.com/roxxploxx/CompAbilityUser) NOTE: This guide is on this fork, which will probably be incorporated into jecrell's soon.

1. Extend CompAbilityUser

```csharp
using RimWorld;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Verse;
using Verse.AI;
using AbilityUser;

namespace UnificaMagica
{

    public class MyCompAbilityUser : CompAbilityUser
    {
        public override void CompTick() {
            base.CompTick();
            if ( IsInitialized ) {
              // any custom code
            }
        }

        public override void PostInitialize() {
            base.PostInitialize();

            // add Abilities
            this.AddPawnAbility(MyNamespaceDefOf.MyAbility);
        }

        public override bool TryTransformPawn() {
          // if true, transforms this pawn into this AbilityUser (i.e. initialize)
          // So, you can have it check for a trait before initializing 
          // by default, it returns true
        }
    }
}

````

2. Create a file to define the ability

````csharp
using System;
using Verse;
using RimWorld;
using AbilityUser;

namespace MyNamespace
{
    [DefOf]
    public static class MyNamespaceDefOf
    {
        public static AbilityDef MyAbility;
    }
}
````

3. Define Abilities in XML

````xml
<?xml version="1.0" encoding="utf-8" ?>
<ThingDefs>

    <ThingDef ParentName="BaseBullet" Class="AbilityUser.ProjectileDef_AbilityLaser">
        <thingClass>AbilityUser.Projectile_AbilityLaser</thingClass>
        <defName>Projectile_MyAbility</defName>
        <label>my ability projectile</label>
        <graphicData>
            <texPath>Things/Projectile/Bullet_Small</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <projectile>
            <flyOverhead>false</flyOverhead>
            <damageDef>Bullet</damageDef>
            <damageAmountBase>10</damageAmountBase>
            <speed>70</speed>
        </projectile>
        <preFiringInitialIntensity>0</preFiringInitialIntensity>
        <preFiringFinalIntensity>20</preFiringFinalIntensity>
        <postFiringInitialIntensity>20</postFiringInitialIntensity>
        <postFiringFinalIntensity>0</postFiringFinalIntensity>
        <preFiringDuration>10</preFiringDuration>
        <postFiringDuration>83</postFiringDuration>
        <StartFireChance>0.000</StartFireChance>
    </ThingDef>

    <ThingDef Class="AbiltyUser.AbilityDef" ParentName="BaseAbility">
        <defName>MyAbility</defName>
        <label>my ability</label>
        <uiIconPath>UI/Glow_Corrupt</uiIconPath>
        <description>Drain another entity of lifeforce.</description>
        <MainVerb Class="AbilityUser.VerbProperties_Ability">
            <verbClass>AbilityUser.Verb_UseAbility</verbClass>
            <tooltipShowProjectileDamage>true</tooltipShowProjectileDamage>
            <tooltipShowExtraDamages>false</tooltipShowExtraDamages>
            <tooltipShowHediffsToApply>false</tooltipShowHediffsToApply>
            <tooltipShowMentalStatesToApply>false</tooltipShowMentalStatesToApply>
            <hasStandardCommand>true</hasStandardCommand>
            <projectileDef>Projectile_MyAbility</projectileDef>
            <abilityDef>MyAbility</abilityDef>
            <warmupTime>1</warmupTime>
            <SecondsToRecharge>10.0</SecondsToRecharge>
            <range>24</range>
            <burstShotCount>1</burstShotCount>
            <ticksBetweenBurstShots>2</ticksBetweenBurstShots>
            <soundCast>MessageBenefit</soundCast>
            <muzzleFlashScale>20</muzzleFlashScale>
            <isPrimary>false</isPrimary>
        </MainVerb>
    </ThingDef>
</ThingDefs>
````

4. To cover:

* loading values from file
* look at the Star Wars for examples
* defining new Abilities in C# code



# CompActivatableEffect

"RimWorld Equippable Component. This allows developers to create an object that can be activated and deactivated when either equipped or on the ground. This code also allows for second layer graphics when activated. (Jedi lightsabers? Check. Sword canes? Check)"

> Github Location: [jecrell/CompActivatableEffect](https://github.com/jecrell/CompActivatableEffect)


# CompSlotLoadable

"Allows modders to create slotted items that can be loaded with various items (ammo, crystals, Diablo style melee stat boosters, you name it)."

> Github Location: [jecrell/CompSlotLoadable](https://github.com/jecrell/CompSlotLoadable)

> Github Location: [roxxploxx/CompSlotLoadable](https://github.com/roxxploxx/CompSlotLoadable) NOTE: This guide is on this fork, which will probably be incorporated into jecrell's soon.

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
