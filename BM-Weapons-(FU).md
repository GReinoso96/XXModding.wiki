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
    byte weaponVar;
    byte sortOrder;
    byte unk2[2];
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
* AilmentType:Like above, but only appears to accept ailments.
* AilmentDamage: Ditto.
* Slots: Up to 3, higher values break the UI and are untested.
* WeaponVar: Weapon Variable value, controls Gunlance shelling and Hunting Horn notes.
* SortOrder: Lower numbers come first when sorting, unchecked.
* unk2: Unknown.

# Notes
* Weapons can use both damage type values at once.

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
| 6 | Poison | |
| 7 | Paralysis | |
| 8 | Sleep | |

Credits: YukiHaze, Vuze