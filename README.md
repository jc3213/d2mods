# Diablo II: Lord of Destruction - Resurrected Mod

## About

This mod backported all possible changes inspired by Diablo II: Resurrected to Diablo II: Lord of Destruction v1.14d

## Installation

### Option 1: Pre-compiled MPQ (Recommended)

1. Download the latest pre-compiled [Patch_D2.mpq](https://github.com/jc3213/d2mods/releases/latest/download/Patch_D2.mpq)
2. Back up your original `Patch_D2.mpq` file in Diablo II installation directory
3. Copy the downloaded `Patch_D2.mpq` into Diablo II installation directory
4. Launch `Game.exe`

---

### Option 2: Direct Mode

1. Download the latest [data.zip](https://github.com/jc3213/d2mods/releases/latest/download/data.zip)
2. Extract the archive into your Diablo II installation directory
   - For example, `E:\Diablo II\data\**`
3. Play with Vanilla
    - Launch `Game.exe` with `-direct -txt` parameters
4. Play with PlugY
    - Locate the `[LAUNCHING]` section and set `Param` to `-direct -txt`
    ```ini
    [LAUNCHING]
    Param=-direct -txt
    ```
    - Launch `PlugY.exe`

### Option 3: Full Package (All-in-One)

1. Download the latest [d2mods-full.zip](https://github.com/jc3213/d2mods/releases/latest/download/d2mods-full.zip)
   - **Note:** The full package includes pre-configured [PlugY](http://plugy.free.fr), along with [D2DX](https://github.com/Jarcho/d2dx)
   - [PlugY](http://plugy.free.fr) is a Diablo II Lord of Destruction UX kit made by Yohann
   - [D2DX](https://github.com/Jarcho/d2dx) combined with D2FPS and SGD2FreeRes is made by Jarcho
2. Extract all contents into your Diablo II installation directory
3. Launch `PlugY.exe`

## Changes

### Skills

#### Amazon

- Bow and Crossbow Skills
    - `Magic Arrow`
        - Base magic damage conversion increased from 1% to **5%**
        - Magic damage conversion per level increased from 1% to **2%**
    - `Multiple Shot`
        - Display `75% Weapon Damage` instead of **Weapon Damage 3/4**
        - Gains **+12% Damage** per level from `Guided Arrow`
            - May not working
    - `Guided Arrow`
        - Gains **+12% Damage** per level from `Multiple Shot`
        - Damage per level increased from +5% to **+7%**
    - `Strafe`
        - Removed `Weapon Damage 3/4`
        - Gains **+5% Damage** per level from `Multiple Shot`
        - Gains **+10% Damage** per level from `Guided Arrow`
        - Gains **+30% Attack Rating**
        - Gains **+9% Attack Rating** per level
    - `Exploding Arrow`
        - Fire damage synergy increased from +12% to **+14%**
        - Fire damage has been increased
    - `Immolation Arrow`
        - Cast delay reduced from 1 second to **0.6** second
        - Average fire damage has been increased
- Javelin and Spear Skills
    - `Power Strike`
        - Lightning damage synergy increased from +10% to **+14%**
        - Removed synergy from `Lightning Fury`
    - `Poison Javelin`
        - Maximum poison damage over skill level 28 has been increased
    - `Impale`
        - **Uninterruptable**
        - Still affected by `Dodge`, `Avoid`, and `Evade` due to LoD engine
    - `Lightning Bolt`
        - Display `75% Weapon Damage` instead of **Weapon Damage 3/4**
    - `Charged Strike`
        - Synergy increased from +10% to **+14%**
        - Removed synergy from `Lightning Fury`
    - `Plague Javelin`
        - Poison damage synergy increased from +10% to **+14%**
        - Poison damage has been significantly increased
        - Reduced poison length
        - Cast delay reduced from 4 seconds to **1** second
    - `Lightning Strike`
        - Lightning damage synergy increased from +8% to **+11%**
        - Removed synergy from `Lightning Fury`
- Passive and Magic Skills
    - `Inner Sight`
        - Radius increased from 13.3 yards to **18** yards
    - `Slow Missiles`
        - Radius increased from 13.3 yards to **18** yards
        - Updated calibration
    - `Valkyrie`
        - Cast delay reduced from 6 seconds to **0.6** second

#### Sorceress

- Cold Spells
    - `Frozen Armor`
        - Base duration increased from 120 seconds to **144** seconds
    - `Frost Nova`
        - Cold damage per level has been increased
    - `Shiver Armor`
        - Base duration increased from 120 seconds to **144** seconds
        - Cold damage per level has been increased
    - `Chilling Armor`
        - Cold damage has been increased
        - Cold damage synergy increased from +7% to **+9%**
        - Base defense increased from +45% to **+60%**
        - Defense per level increased from +5% to **+9%**
        - Duration per level increased from +6 seconds to **+12** seconds
- Lightning Spells
    - `Nova`
        - Gains **+5% Lightning Damage** per level from `Static Field`
    - `Thunder Storm`
        - Gains **+7% Lightning Damage** per level from `Static Field`
        - Base duration increased from 32 seconds to **144** seconds
        - Duration per level increased from +5 seconds to **+24** seconds
        - Display **Radius**
    - `Energy Shield`
        - Duration per level reduced from +60 seconds to **+24** seconds
        - Display **Mana Consumption**
- Fire Spells
    - `Inferno`
        - Base range increased from 3.3 yards to **5.3** yards
        - Fire damage has been increased
        - Fire damage synergy from `Warmth` increased from +13% to **+16%**
        - Mana per second reduced from 7 to **4**
    - `Blaze`
        - Fire damage per level has been increased
        - Fire damage synergy from `Warmth` increased from +4% to **+6%**
        - Gains **+2% Walk/Run Speed** per level when activated
        - Removed synergy from `Fire Wall`
    - `Fire Ball`
        - Radius display has been corrected to **2.6** yards
    - `Fire Wall`
        - Base range increased from 4 yards to **6** yards
    - `Hydra`
        - Removed cast delay, limited up to 6 hydras

#### Necromancer

- Summoning Spells
    - `Blood Golem`
        - Gains **+20% Life** per level
        - Base damage has been increased
        - Damage per level increased from +35% to **+55%**
    - `Iron Golem`
        - Thorns now does flat damage
        - Display **Thorns Damage**
- Poison and Bone Spells
    - `Bone Spear`
        - Damage synergy increased from +7% to **+8%**
    - `Bone Spirit`
        - Damage synergy increased from +6% to **+8%**
- Curses
    - `Weaken`
        - Gains **-1% Enemy Damage** per level
    - `Decrepify`
        - Display **Detailed Weakening**

#### Paladin

- Offensive Auras
    - `Might`
        - Removed **Minimum Mana Cost: 1**
    - `Holy Fire`
        - Fire damage damage has been significantly increased
        - Fire damage synergy from `Resist Fire` increased from +18% to **+21%**
        - Fire damage synergy from `Salvation` increased from +6% to **+10%**
    - `Thorns`
        - Gains `Attacker Takes Damage of` when activated
    - `Blessed Aim`
        - Display **Attack Rating (Passive)**
    - `Holy Freeze`
        - Maximum aura cold damage has been doubled
    - `Holy Shock`
        - Maximum aura lightning damage has been doubled
    - `Sancturary`
        - Maximum aura magic damage has been doubled
        - Removed **Minimum Mana Cost: 1**
        - Removed hidden **Mana Cost: 1**
- Defensive Auras
    - `Resist Fire`
        - Display additional **Maximum Fire Resist**
    - `Resist Cold`
        - Display additional **Maximum Cold Resist**
    - `Resist Lightning`
        - Display additional **Maximum Lightning Resist**
- Combat Skills
    - `Sacrifice`
        - Damage to self is reduced by 1% every 3 skill levels
        - Minimum damage to self is **1%**
    - `Holy Bolt`
        - Heal synergy increased from +15% to **+20%**
        - Removed magic damage synergy from `Blessed Hammer`
    - `Conversion`
        - Maximum chance of conversion increased from 50% to **90%**
    - `Fist of the Heavens`
        - Cast delay reduced from 1 second to **0.4** second

#### Barbarian

- Combat Masteries
    - `Sword Mastery`
        - Base attack rating increased from +28% to **+40%**
    - `Axe Mastery`
        - Base attack rating increased from +28% to **+40%**
    - `Mace Mastery`
        - Base attack rating increased from +28% to **+40%**
    - `Pole Arm Mastery`
        - Base attack rating increased from +30% to **+44%**
    - `Throwing Mastery`
        - Base attack rating increased from +30% to **+44%**
        - Gains **+8-55% Chance to Pierce**
    - `Spear Mastery`
        - Base attack rating increased from +30% to **+44%**
- Combat Skills
    - `Leap`
        - Base radius increased from 4.6 yards to **7.3** yards
        - Display **Knockback Radius**
    - `Double Swing`
        - Fixed mana cost calibration
    - `Double Throw`
        - Gains **+16% Damage**
        - Gains **+8% Damage** per level
    - `Leap Attack`
        - Base radius increased from 4.6 yards to **7.3** yards
        - Base damage increased from +100% to **+200%**
        - Base attack rating increased from +50% to **+100%**
        - Attack rating per level increased from +15% to **+20%**
        - Mana cost increased from 9 to **10**
        - Gains base physical damage
            - Not area attack yet, **Help wanted**
    - `Frenzy`
        - Gains **+0.4 Seconds** per level from `Increased Stamina`
    - `Whirlwind`
        - Base damage increased from -50% to **+30%**
        - Damage per level reduced from +8% to **+5%**
        - Gains **+50% Attack Rating**
    - `Berserk`
        - Damage synergy from ~~`Shout`~~ changed to `Battle Orders`
- Warcries
    - `Shout`
        - Base duration increased from 20 seconds to **30** seconds
    - `Find Item`
        - Gains **+1% Chance** per level from `Find Potion`
    - `Grim Ward`
        - Base radius increased from ~~2~~ to **4** yards
        - Gains **Slows Enemy: 11%-75%**
        - Gains **Enemy Damage Taken: 20%**
        - Gains **+5% Damage Taken** per level from `Find Potion`
    - `War Cry`
        - Physical damage has been increased
    - `Battle Command`
        - Base duration increased from 5 seconds to **30** seconds

#### Druid

- Shape Shifting
    - `Werebear`
        - Damage per level increased from +8% to **+15%**
        - Base defense increased from +25% to **+40%**
        - Defense per level increased from +6% to **+10%**
    - `Maul`
        - Damage per charge increased from +20% to **+30%**
        - Gains **+3% Attack Speed** per charge
        - Base attack rating increased from +20% to **+40%**
        - Attack rating per level increased from +10% to **+15%**
    - `Rabies`
        - Poison damage synergy increased from +18% to **+20%**
        - Attack rating per level increased from +7% to **+10%**
    - `Fire Claw`
        - Synergies removed from `Fissure` and `Volcano`
        - Fire damage has been significantly increased
    - `Shock Wave`
        - Damage synergy from `Maul` increased from +5% to **+10%**
    - `Fury`
        - Attack rating per level increased from 7% to **10%**
- Summoning
    - `Raven`
        - Gains **+12% Damage** per level from `Summon Spirit Wolf`, `Summon Dire Wolf` and `Summon Grizzly`
        - Physical damage has been significantly increased
        - Display **Attack Rating**
        - Attack rating per level increased from +15% to **+30%**
    - `Poison Creeper`
        - Gains **+10% Poison Damage** per level from `Rabies`
        - Poison damage has been significantly increased
    - `Summon Spirit Wolf`
        - Won't replace **Dire Wolves** and **Grizzly**
        - Base life has been increased
        - Gains **+10% Life** per level
        - Life synergy from `Summon Dire Wolf` reduced from 25% to **15%**
        - Deals cold damage
        - Cold damage per level has been increased
    - `Carrion Vine`
        - Base life steal increased from 3% to **4%**
        - Gains **+1% Life Steal** per level
    - `Summon Dire Wolf`
        - Won't replace **Spirit Wolves** and **Grizzly**
        - Base life has been increased
        - Damage has been increased
        - Defense display has been corrected
    - `Solar Creeper`
        - Base mana steal increased from 1% to **4%**
        - Gains **+1% Mana Steal** per level
    - `Spirit of Barbs`
        - Removed base radius ~~20 yards~~
        - Changed ~~`% Damage Returned`~~ to `Attacker Takes Damage of`
    - `Summon Grizzly`
        - Won't replace **Spirit Wolves** and **Dire Wolves**
        - Base life has been increased
        - Gains **+10% Life** per level
        - Life synergy from `Summon Dire Wolf` reduced from 25% to **15%**
- Elemental
    - `Molten Boulder`
        - Damage synergy increased from +10% to **+12%**
        - Cast delay reduced from 2 seconds to **1** second
    - `Arctic Blast`
        - Cold damage has been increased
        - Removed synergy from `Hurricane`
    - `Volcano`
        - Damage synergy increased from +12% to **+16%**
    - `Armageddon`
        - Display **Physical Damage**
        - Physical damage has been significantly increased
        - Gains **+18% Damage** instead of **+14% Fire Damage** per level from `Volcano`
        - Removed restriction to player sight
        - Removed restriction to `Hurricane`
        - Removed cast delay
    - `Hurricane`
        - Removed cast delay

#### Assassin

- Traps
    - `Fire Blast`
        - Fire damage synergy increased from +9% to **+11%**
        - Removed synergy from `Death Sentry`
    - `Shock Web`
        - Lightning damage synergy increased from 11% to **17%**
        - Removed synergy from `Death Sentry`
    - `Blade Sentinel`
        - Changed ~~**Weapon Damage 3/8**~~ aka (37.5%) to **75% Weapon Damage**
        - Gains **+10% Damage** per level from `Blade Fury` and `Blade Shield`
        - Cast delay reduced from 2 seconds to **1** second
    - `Charged Sentry`
        - Lightning damage synergy increased from +6% to **+9%**
        - Removed synergy from `Death Sentry`
    - `Wake of Fire`
        - Fire damage synergy increased from +8% to **+10%**
    - `Blade Fury`
        - Gains **+10% Damage** per level from `Blade Sentinel` and `Blade Shield`
        - Gains **+10% Attack Rating** per level
        - Display **Attack Rating**
    - `Lightning Sentry`
        - Lightning damage synergy increased from +12% to **+18%**
        - Removed synergy from `Death Sentry`
    - `Wake of Inferno`
        - Fire damage synergy increased from +7% / +10% to **+18%**
        - Base fire damage has been significantly increased
        - Removed synergy from `Death Sentry`
        - Display inferno range
    - `Blade Shield`
        - Changed ~~**Weapon Damage 1/4**~~ aka (25%) to **75% Weapon Damage**
        - Gains **+10% Damage** per level from `Blade Sentinel` and `Blade Fury`
        - Base duration increased from 20 seconds to **120** seconds
        - Duration per level increased from +5 seconds to **+12** seconds
- Shadow Disciplines
    - `Fade`
        - Display **Damage Resist**
    - `Shadow Warrior`
        - Cast delay reduced from 6 seconds to **0.6** second
        - Defense display has been corrected
    - `Venom`
        - Duration per level increased from 4 seconds to **12** seconds
    - `Shadow Master`
        - Cast delay reduced from 6 seconds to **0.6** second
        - Minimum resist all increased from +5% to **+17%**
- Martial Arts
    - `Tiger Strike`
        - Base attack rating increased from +15% to **+25%**
        - Attack rating per level increased from +7% to **+10%**
    - `Dragon Talon`
        - **Uninterruptable**
    - `Fists of Fire`
        - Base attack rating increased from +15% to **+25%**
        - Attack rating per level increased from +7% to **+10%**
        - Fire damage radius increased from 2.6 yards to **4** yards
    - `Dragon Claw`
        - Damage per level increased from +5% to **+15%**
    - `Cobra Strike`
        - Base attack rating increased from +15% to **+25%**
        - Attack rating per level increased from +7% to **+10%**
    - `Claws of Thunder`
        - Base attack rating increased from +15% to **+25%**
        - Attack rating per level increased from +7% to **+10%**
    - `Dragon Tail`
        - **Uninterruptable**
        - Damage per level increased from +10% to **+20%**
    - `Blades of Ice`
        - Base attack rating increased from +15% to **+25%**
        - Attack rating per level increased from +7% to **+10%**
    - `Dragon Flight`
        - **Uninterruptable**
        - Damage per level increased from +25% to **+35%**
        - Removed cast delay
    - `Phoenix Strike`
        - Base attack rating increased from +15% to **+25%**
        - Attack rating per level increased from +7% to **+10%**

### Unique Items

- `Pluckeye`
    - **Short Bow**
    - Added **+25% Increased Attack Speed**
- `Rogue's Bow`
    - **Composite Bow**
    - Added **+1-3 Fire/Cold Arrow (Amazon Only)**
- `Bane Ash`
    - **Short Staff**
    - Removed **+20% Increased Attack Speed**
    - Removed **+50-60% Enhanced Damage**
    - Added **+20% Faster Cast Rate**
- `Gravenspine`
    - **Yew Wand**
    - Added **+10% Faster Cast Rate**
- `Blinkbat's Form`
    - **Leather Armor**
    - Faster Run/Walk increased from 10% to **30%**
    - Added **+1 Mana After Each Kill**
- `The Battlebranch`
    - **Poleaxe**
    - Base item level reduced from 34 to **30**
    - Required level reduced from 25 to **17**
- `The Ward`
    - **Gothic Shield**
    - Added **Socketed (1)**
- `Bloodletter`
    - **Gladius**
    - Added **+20% Faster Run/Walk**
- `Manald Heal`
    - **Ring**
    - Added **+10% Faster Cast Rate**
- `Dimoak's Hew`
  - **Bardiche**
  - Enhanced Damage increased from +100% to **+100-150%**
  - Changed ~~+15 Dexterity~~ to **+20 Strength**
- `Serpent Lord`
  - **Long Staff**
  - Enhanced Damage increased from +30-40% to **+40-80%**
  - Added **+15% Increased Attack Speed**
  - Added **+5 Minimum Damage**
- `Griswold's Edge`
  - **Broad Sword**
  - Changed ~~Knockback~~ to **4% Chance To Cast Level 1 Amplify Damage On Striking**
  - Enhanced Damage increased from +80-120% to **+100-160%**
  - Added **Slows Target By 25%**
- `The Salamander`
  - **Battle Staff**
  - Added **+10% Faster Cast Rate**
  - Fire Skills increased from +2 to **+3**
  - Fire Ball (Sorceress) increased from +2 to **+4**
- `The Tannr Gorerod`
  - **Pike**
  - Enhanced Damage increased from +80-100% to **+200-220%**
  - Added **5-9% Life Stolen Per Hit**
- `The Grim Reaper`
  - **War Scythe**
  - Enhanced Damage increased from +20% to **+80-120%**
  - Mana Stolen Per Hit increased from 5% to **5-9%**
- `Silks of the Victor`
  - **Ancient Armor**
  - Added **+20% Faster Run/Walk**
  - Added **+30% Increased Attack Speed**
  - Added **+50-100% Enhanced Damage**
  - Added **+15% Chance To Find Magic Items**
- `The Impaler`
  - **War Spear**
  - Enhanced Damage increased from +140-170% to **+170-240%**
  - Added **Repairs 1 Durability in 4 Seconds**
- `Coldkill`
  - **Hatchet**
  - Cold Damage increased from +40 to **+80-100 Cold Damage**
  - Enhanced Damage increased from +150-190% to **+160-200%**
- `The Atlantean`
  - **Ancient Sword**
  - Enhanced Damage increased from +200-250% to **+250-300%**
  - Added **+2-5 To Zeal (Paladin Only)**
  - Added **+100-125 Attack Rating**
  - Added **Requirements -20%**
  - Required Level reduced from 42 to **35**
- `Lava Gout`
  - **Battle Gauntlets**
  - Chance To Cast Level 10 Enchant On Striking increased from 2% to **5%**
  - Changed ~~Half Freeze Duration~~ to **Cannot Be Frozen**
- `Earthshaker`
  - **Battle Hammer**
  - Added **+3-5 To Fire Claw (Druid Only)**
- `Grim's Burning Dead`
  - **Grim Scythe**
  - Added **15% Reanimate As: Burning Dead Archer**
  - Added **+3-5 To Fire Golem (Necromancer Only)**
  - Necromancer Skill Levels increased from +3 to **+4**
- `Swordguard`
  - **Executioner Sword**
  - All Resistances increased from +10-20 to **+20-30**
  - Enhanced Damage increased from +170-180% to **+180-230%**
  - Defense (Based on Character Level) increased from +5-495 to **+7-779**
  - Added **Replenish Life +10-15**
  - Added **Attacker takes damage of 15-25**
- `Demonhorn's Edge`
  - **Destroyer Helm**
  - Increased Attack Speed increased from +10% to **+20%**
  - Added **+1 To Barbarian Skills**
- `Veil of Steel`
  - **Spired Helm**
  - Added **+2 To All Skills**
  - Added **Physical Damage Received Reduced by 15-25%**
  - Added **Magic Resist +20-40%**
- `Ethereal Edge`
  - **Silver-Edged Axe**
  - Enhanced Damage increased from +150-180% to **+220-260%**
  - Increased Attack Speed increased from +25% to **+40%**
  - Added **+2-198 To Maximum Damage (Based on Character Level)**
- `Executioner's Justice`
  - **Glorious Axe**
  - Enhanced Damage increased from +240-290% to **+260-300%**
  - Changed ~~50% Chance To Cast Level 6 Decrepify~~ to **25% Chance To Cast Level 13 Amplify Damage** When You Kill An Enemy
  - Increased Attack Speed increased from +30% to **+40%**
  - Added **+15 Life After Each Kill**
  - Added **+5 To Mana After Each Kill**


### Set Items

#### Angelic Raiment

- `Angelic Sickle`
    - **Sabre**
    - Added **+6 Damage** 
        - 3 pieces bonus
- `Angelic Mantle`
    - **Ring Mail**
    - Added **+100% Damage to Undead**
        - 3 pieces bonus
- **Full Set**
    - Added **+1 to All Skills**

#### Isenhart's Armory

- `Isenhart's Lightbrand`
    - **Broad Sword**
    - Increased Attack Speed increased from +20% to **+40%**
    - +5-495 Attack Rating (Based on Character Level)
        - Removed ~~2 pieces bonus~~
    - Added **+2-198 To Maximum Damage (Based on Character Level)**
        - 3 pieces bonus
- `Isenhart's Parry`
    - **Gothic Shield**
    - Added **Cold Resist +15%**
        - 3 pieces bonus due to LoD engine limit
    - Added **Fire Resist +15%**
        - 3 pieces bonus due to LoD engine limit
- `Isenhart's Case`
    - **Breast Plate**
    - Added **Magic Resist +25%**
- `Isenhart's Horns`
    - **Full Helm**
    - Added **+5% Life stolen per hit**
- **Full Set**
    - Faster Run/Walk increased from +20% to **+30%**
    - Added **+25% Faster Hit Recovery**

### Runewords

- **Bulwark**
    - Works on `Helms`
    - `Shael Rune` + `Io Rune` + `Sol Rune`
- **Cure**
    - Works on `Helms`
    - `Shael Rune` + `Io Rune` + `Tal Rune`
- **Eternity**
    - Works on `Melee Weapons`, and **`Missile Weapons`**
    - `Amn Rune` + `Ber Rune` + `Ist Rune` + `Sol Rune` + `Sur Rune`
        - Enhanced Damage increased from +260-310% to **+300-390%**
        - Changed to ~~Level 8 Revive (88 Charges)~~ to **+5 To Revive (O skill)**
        - Changed ~~Replenish Life +16~~ to **+30% Increased Attack Speed**
            - Due to LoD Engine limit
        - Changed ~~Regenerate Mana 16%~~ to **+3-297 To Maximum Damage (Based on Character Level)**
            - Due to LoD Engine limit
- **Flickering Flame**
    - Works on `Helms`
    - `Nef Rune` + `Pul Rune` + `Vex Rune`
- **Ground**
    - Works on `Helms`
    - `Shael Rune` + `Io Rune` + `Ort Rune`
- **Hearth**
    - Works on `Helms`
    - `Shael Rune` + `Io Rune` + `Thul Rune`
- **Hysteria**
    - Works on `Body Armors`
    - `Shael Rune` + `Ko Rune` + `Eld Rune`
- **Infinity**
    - Works on `Polearms`, and **`Spears`**
    - `Ber Rune` + `Mal Rune` + `Ber Rune` + `Ist Rune`
- **Insight**
    - Works on `Polearms`, `Staves`, and **`Missile Weapons`**
    - `Ral Rune` + `Tir Rune` + `Tal Rune` + `Sol Rune`
- **Mania**
    - Works on `Weapons`
    - `Shael Rune` + `Ko Rune` + `Eld Rune`
- **Metamorphosis**
    - Works on `Healms`
    - `Io Rune` + `Cham Rune` + `Fal Rune`
- **Mist**
    - Works on `Missile Weapons`
    - `Cham Rune` + `Shael Rune` + `Gul Rune` + `Thul Rune` + `Ith Rune`
- **Obedience**
    - Works on `Polearms`, and **`Spears`**
    - `Hel Rune` + `Ko Rune` + `Thul Rune` + `Eth Rune` + `Fal Rune`
- **Obsession**
    - Works on `Staves`
    - `Zod Rune` + `Ist Rune` + `Lem Rune` + `Lum Rune` + `Io Rune` + `Nef Rune`
- **Plague**
    - Works on `Swords`, `Knives`, and `Claws`
    - `Cham Rune` + `Shael Rune` + `Um Rune`
- **Pride**
    - Works on `Polearms`, and **`Spears`**
    - `Cham Rune` + `Sur Rune` + `Io Rune` + `Lo Rune`
- **Temper**
    - Works on `Helms`
    - `Shael Rune` + `Io Rune` + `Thul Rune`
- **Unbending Will**
    - Works on `Swords`
    - `Fal Rune` + `Io Rune` + `Ith Rune` + `Eld Rune` + `El Rune` + `Hel Rune`
- **Wisdom**
    - Works on `Helms`
    - `Pul Rune` + `Ith Rune` + `Eld Rune`

### Hirelings

- **General**
    - Unified base stats and scaling across all difficulties
- `Rogue Scout`
    - **Act 1**
    - **Cold**: Added `Freezing Arrow`
    - **Fire**: Added `Exploding Arrow`
- `Iron Wolf`
    - **Act 3**
    - Increased base **Resistances**
    - **Fire**: Replaced `Inferno` with `Fire Bolt`; added `Enchant`
    - **Cold**: Replaced `Frozen Armor` with `Chilling Armor`
    - **Lightning**: Added `Static Field`
- `Barbarian`
    - **Act 5**
    - Increased base **Life** and **Defense**
    - Added `Battle Cry`

### Horadric Cube

- Basic Set Weapons → Exceptional
    - `Ral Rune` + `Sol Rune` + `Perfect Emerald`
- Exceptional Set Weapons → Elite
    - `Lum Rune` + `Pul Rune` + `Perfect Emerald`
- Basic Set Armors → Exceptional
    - `Tal Rune` + `Shael Rune` + `Perfect Diamond`
- Exceptional Set Armors → Elite
    - `Ko Rune` + `Lem Rune` + `Perfect Diamond`

### Dungeons

#### Act 1

- `Underground Passage Level 2`
    - Increased Level from 83 to **85**

#### Act 2

- `Stony Tomb Level 1`
    - Increased Level from 78 to **85**
- `Stony Tomb Level 2`
    - Increased Level from 79 to **85**

#### Act 3

- `Spider Cave`
    - Increased Level from 79 to **85**
- `Spider Cavern`
    - Increased Level from 79 to **85**
- `Swampy Pit Level 1`
    - Increased Level from 80 to **85**
- `Swampy Pit Level 2`
    - Increased Level from 81 to **85**
- `Swampy Pit Level 3`
    - Increased Level from 82 to **85**
- `Sewers Level 1`
    - Increased Level from 84 to **85**
- `Ruined Temple`
    - Increased Level from 84 to **85**
- `Disused Fane`
    - Increased Level from 84 to **85**
- `Forgotten Reliquary`
    - Increased Level from 84 to **85**

#### Act 5

- `Echo Chamber`
    - Increased Level from 84 to **85**
- `Glacial Caves Level 2`
    - Increased Level from 83 to **85**
- `Hell 1`
    - Increased Level from 81 to **85**
- `Hell 2`
    - Increased Level from 82 to **85**
- `Hell 3`
    - Increased Level from 83 to **85**

### Weapons

#### Knives

- `Blade`
    - Maximum sockets increased from 2 to **3**
- `Stilleto`
    - Maximum sockets increased from 2 to **3**
- `Legend Spike`
    - Maximum sockets increased from 2 to **3**

#### Throwing Weapons

- `Throwing Knife`
    - Quantity increased from 160 to **240**
- `Throwing Axe`
    - Quantity increased from 130 to **200**
- `Balanced Knife`
    - Quantity increased from 160 to **240**
- `Balanced Axe`
    - Quantity increased from 130 to **200**
- `Javelin`
    - Quantity increased from 60 to **90**
- `Pilum`
    - Quantity increased from 50 to **75**
- `Short Spear`
    - Quantity increased from 40 to **60**
- `Glaive`
    - Quantity increased from 40 to **60**
- `Throwing Spear`
    - Quantity increased from 80 to **120**
 - `Battle Dart`
    - Quantity increased from 160 to **240**
- `Francisca`
    - Quantity increased from 130 to **200**
- `War Dart`
    - Quantity increased from 160 to **240**
- `Hurlbat`
    - Quantity increased from 130 to **200**
- `War Javelin`
    - Quantity increased from 60 to **90**
- `Great Pilum`
    - Quantity increased from 50 to **75**
- `Simbilan`
    - Quantity increased from 40 to **60**
- `Spiculum`
    - Quantity increased from 20 to **30**
- `Harpoon`
    - Quantity increased from 80 to **120**
- `Flying Knife`
    - Quantity increased from 200 to **300**
- `Flying Axe`
    - Quantity increased from 180 to **270**
- `Winged Knife`
    - Quantity increased from 200 to **300**
- `Winged Axe`
    - Quantity increased from 180 to **270**
- `Hyperion Javelin`
    - Quantity increased from 100 to **150**
- `Stygian Pilum`
    - Quantity increased from 90 to **140**
- `Balrog Spear`
    - Quantity increased from 80 to **120**
- `Ghost Glaive`
    - Quantity increased from 75 to **120**
- `Winged Harpoon`
    - Quantity increased from 80 to **120**

### Quiver

- `Arrows`
    - Quantity increased from 350 to **500**
- `Bolts`
    - Quantity increased from 250 to **500**

### Gem

- `Ruby`
    - Same drop rate as `Amethyst`
- `Topaz`
    - Same drop rate as `Amethyst`
- `Sapphire`
    - Same drop rate as `Amethyst`
- `Diamond`
    - Same drop rate as `Amethyst`
- `Emerald`
    - Same drop rate as `Amethyst`
- `Skull`
    - Same drop rate as `Amethyst`

### Misc

- `Stash` size increased from 6x8 to **10x10**
