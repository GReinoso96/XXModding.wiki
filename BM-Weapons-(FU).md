# Weapon Base Data (weaponXXBaseData.wXXd)

Length of each entry varies depending on the weapon:

| Weapon ID | Name | Length |
| - | - | - |
| 00 | Great Sword | 33 |
| 01 | Sword and Shield | 33 |
| 02 | Hammer | 33 |
| 03 | Lance | 33 |
| 04 | Heavy Bowgun | 32 |
| 05 | Unused | |
| 06 | Light Bowgun | 32 |
| 07 | Long Sword | 33 |
| 08 | Switch Axe | 34 |
| 09 | Gunlance | 34 |
| 10 | Bow | 33 |
| 11 | Dual Blades | 34 |
| 12 | Hunting Horn | 33 |
| 13 | Insect Glaive | 34 |
| 14 | Charge Blade | 34 |

You can programatically check the type by calculating `(Total Filesize - Header Size) / Entry Count`.

```
u32 header;
u32 entry_count;

for n in entry_count {
    u32 id;
    u16 model;
    u16 sound;
    u8  unk0;
    u8  max_level;
    u8  max_level_gr;
    u8  rare; // 0 = Rare-1
    u32 price; // Crafting and upgrading prices are calculated from this value
    u8  unk1;
    if length >= 33 {
        u8  status_id; // None, Fire, Water, Thunder, Dragon, Ice, Poison, Paralysis, Sleep, Blast
    }
    if length == 34 {
        u8 variable; // Depends on the weapon type
    }
    u8  color_id;
    u16 unk2;
    u16 flags; // Seregios, Chaos Gore weapon skills, Deviant Weapon
    u8  upgrade_1_level; // At which level does this upgrade unlock
    u8  upgrade_1_id; // Weapon ID to upgrade into
    u8  upgrade_2_level;
    u8  upgrade_2_id;
    u8  upgrade_3_level;
    u8  upgrade_3_id;
    u8  upgrade_4_level;
    u8  upgrade_4_id;
    u8  upgrade_5_level;
    u8  upgrade_5_id;
}
```

# Weapon Level Data (weaponXXLevelData.wXXd)

Only checked SnS for now, structure varies between weapons

```
u32 header;
u32 entry_count;

for n in entry_count {
    u32 id;
    u8  weapon_id; // Weapon ID this belongs to
    u8  level;
    u8  sharpness_id;
    u8  sharpness_amount; // Actual sharpness: 150 + (25 * sharpness_amount)
    u16 attack; // Raw
    s8  defense;
    s8  affinity;
    s16 status_amount; // Elemental/Ailment damage
    u8  slots;
}
```

# Weapon Craft Data (weaponCreateWXX.wcd)

```
u32 header;
u32 entry_count;

for n in entry_count {
    u16 level;
    u16 base_weapon_id;
    u16 unlock_flags;
    u16 item_1_id;
    u8  item_1_amount;
    u8  item_1_required;
    u16 item_2_id;
    u8  item_2_amount;
    u8  item_2_required;
    u16 item_3_id;
    u8  item_3_amount;
    u8  item_3_required;
    u16 item_4_id;
    u8  item_4_amount;
    u8  item_4_required;
    u32 unk;
    u16 scrap_1_id; // Scraps produced upon crafting
    u16 scrap_1_amount;
    u16 scrap_2_id;
    u16 scrap_2_amount;
    u16 scrap_3_id;
    u16 scrap_3_amount;
}
```

# Old Page - to be purged

```
struct WeaponData {
    int16 model;
    byte rarity;
    byte unk1;
    int32 price;
    int16 sharpness;
    int16 damage;
    byte defense;
    byte affinity;
    byte elementalType;
    byte elementalDamage;
    byte ailmentType;
    byte ailmentDamage;
    byte slots;
    byte unk2;
    byte weaponVar;
    byte sortOrder;
    byte unk3[2];
}
```

* Model: Model used by the weapon, it also decides what class a weapon belongs to.
* Rarity: Rarity level of the weapon, starts at 00 meaning Rare-1.
* unk1: Unknown, always zero.
* Price: Zenny price, the value when crafting a weapon is half of this.
* Sharpness: Sharpness ID, pretty much trial and error.
* Damage: True raw damage of the weapon, check below for a chart.
* Defense: Extra defense given by the weapon.
* Affinity: The weapon's base affinity.
* ElementalType: Type of element, check below for a chart.
* ElementalDamage: Value in-game is this multiplied by 10.
* AilmentType: Like above, but only appears to accept ailments.
* AilmentDamage: Ditto.
* Slots: Up to 3, higher values break the UI and are untested.
* unk2: Unknown.
* WeaponVar: Weapon Variable value, controls Gunlance shelling and Hunting Horn notes.
* SortOrder: Lower numbers come first when sorting, unchecked.
* unk3: Unknown.

# Information
* Weapons can use both damage type values at once.

| Value | Gunlance | Hunting Horn |
| --- | --- | --- |
| 00 | Normal Lv1 | WBR |
| 01 | Spread Lv1 | WYR |
| 02 | Long Lv1 | WGR |
| 03 | Normal Lv2 | WBY |
| 04 | Spread Lv2 | WGY |
| 05 | Long Lv2 | WGB |
| 06 | Normal Lv3 | PBR |
| 07 | Spread Lv3 | PYR |
| 08 | Long Lv3 | PBY |
| 09 | Normal Lv4 | PGY |
| 0A | Spread Lv4 | PGB |
| 0B | Long Lv4 | PGR |
| 0C | ... | WGC |
| 0D | | WYC |
| 0E | | WCB |
| 0F | | WCR |
| 10 | | PGC |
| 11 | | PYC |
| 12 | | PCB |
| 13 | | PCR |
| 14 | | BlBlBl|
| R: Red | G: Green | B: Blue |
| Y: Yellow | C: Cyan | P: Pink |
| W: White | Bl: Black | |

| Weapon Type | In-game damage multiplier |
| --- | --- |
| GS & LS | 4.8 |
| SnS & DB | 1.4 |
| Hammer & HH | 5.2 |
| Lance & GL | 2.3 |
| Gunner | 1.2 |

| Value | Elemental Type | Ailment Type |
| --- | --- | --- |
| 1 | Fire | Poison |
| 2 | Water | Paralysis |
| 3 | Thunder | Sleep |
| 4 | Dragon | |
| 5 | Ice | |

Credits: YukiHaze, Vuze