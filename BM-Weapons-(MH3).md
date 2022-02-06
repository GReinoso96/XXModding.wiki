```
struct WeaponData_MH3 {
	byte unk1;
	byte model;
	byte rarity;
	byte unk2;
	int32 price;
	int16 sharpness;
	int16 damage;
	byte defense;
	byte affinity;
	byte elementType;
	byte elementDamage;
	byte ailmentType;
	byte ailmentDamage;
	byte slots;
	byte variable;
	byte unk3[2];
	byte boostType;
	byte unk4;
}
```

# Offsets

| Weapon Class | Offset (File) (USA) | Offset (Memory) (USA) |
| --- | --- | --- |
| Great Sword | 0x2EA60 | 0x80897860 |
| Sword and Shield | 0x2F330 | 0x80898130 |
| Hammer | 0x2FBD0 | 0x808989D0 |
| Switch Axe | 0x30800 | 0x80899600 |
| Lance | 0x30DD0 | 0x80899BD0 |
| Long Sword | 0x303E0 | 0x808991E0 |

# Variable values
## Switch Axe

| Value | Phial Type |
| --- | --- |
| 0 | Power |
| 1 | Element |
| 2 | Paralysis |
| 3 | Dragon |

## Elements

| Value | Element |
| --- | --- |
| 1 | Fire |
| 2 | Water |
| 3 | Thunder |
| 4 | Dragon |
| 5 | Ice |

## Ailments

| Value | Ailment |
| --- | --- |
| 1 | Poison |
| 2 | Paralysis |
| 3 | Sleep |