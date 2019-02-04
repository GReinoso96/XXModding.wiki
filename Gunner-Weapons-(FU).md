```
struct WeaponDataGun_MHFU {
	int16 model;
	byte rarity;
	byte unk1;
	int32 price;
	int16 damage;
	byte defense;
	byte recoil;
	byte slots;
	byte affinity;
	byte sortOrder;
	byte ammoConfig; //Charge Attack
	byte elementType; //Bows
	byte elementDamage; //Bows
	byte reload;
	byte unk2[4];
	bit ammoUsable1;
	bit ammoUsable2;
	bit ammoUsable3;
	bit ammoUsable4;
	bit ammoUsable5;
	bit ammoUsable6;
	bit ammoUsable7;
	bit ammoUsable8;
}
```

* Model: Weapon Model.
* Rarity: Weapon rarity, 00 = Rare-1.
* Unk1: Unknown.
* Price: Double what the smithy says when crafting.
* Damage: Damage, value in-game is multiplied by 1.2.
* Defense: Defense boost from the weapon.
* Recoil: Recoil, check table below, Bowgun only.
* Slots: Number of slots.
* Affinity: Affinity
* Sort Order: Lower numbers come first when auto-sorting.
* Ammo Config: Changes number of shots for each ammo (Bowgun) and type of charged shot (Bow).
* Element Type: Elemental damage type, Bow only.
* Element Damage: Actual elemental damage, value in-game is multiplied by 10, Bow only.
* Reload: Reload speed, check table below, Bowgun only.
* Unk2: Unknown
* Ammo Usable1: Bowgun and Bow ammo availability, check tables below, Bows only use the first 2.

# Coatings

| . | Bit 1 | Bit 2 |
| - | ----- | ----- |
| 0 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Empty.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Empty.png]] |
| 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Empty.png]] |
| 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |
| 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |
| 4 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] |
| 5 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] |
| 6 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |
| 7 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |
| 8 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Empty.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] |
| 9 | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] |
| A | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |
| B | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |
| C | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] |
| D | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] |
| E | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |
| F | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Close Range.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Sleep.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Paralysis.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Poison.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Coating-Power.png]] |

* It appears there's a dummy coating.

# Bowgun Ammo

| . | Bit 1 | Bit 2 | Bit  3 | Bit 4 | Bit 5 | Bit 6 | Bit 7 | Bit 8 |
| - | ---------- | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| 0 | Nothing | Nothing | Nothing | Nothing | Nothing | Nothing | Nothing | Nothing |
| 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 1 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 1 |
| 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 2 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 2 |
| 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 23 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 12 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 12 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] All |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] All |
| 4 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 1 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 1 |
| 5 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 13 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 13 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 1 |
| 6 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 23 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 23 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 12 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 2 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 2 |
| 7 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 23 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 12 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3  | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] All |
| 8 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 2 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 2 |
| 9 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 1 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 3 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 1 |
| A | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 2 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 13 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 2 |
| B | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 23 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 12 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 12 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 13 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] 2 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] All |
| C | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 12 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 3 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 23 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] All |
| D | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 12 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 13 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 1 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] 23 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] All [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 1 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] All [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 1 |
| E | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 12 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] 23 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] 2 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] All [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] 2 |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] All [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] 2 |
| F | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 12 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 23 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] 1 [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] All |[[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] All [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] 3 | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] All [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] All | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]][[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]]| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] All [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] All |

| Icon | Description | Icon | Description |
| ---- | ----------- | ---- | ----------- |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Normal.png]] | Normal | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Recovery.png]] | Recovery |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pierce.png]] | Pierce | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Poison.png]] | Poison |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Pellet.png]] | Pellet | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paralysis.png]] | Paralysis |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Crag.png]] | Crag | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Sleep.png]] | Sleep |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Clust.png]] | Clust | | |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Fire.png]] | Flame | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Tranq.png]] | Tranq|
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Water.png]] | Water | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Paint.png]] | Paint |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Thunder.png]] | Thunder | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Demon.png]] | Demon |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Ice.png]] | Freeze | [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Armor.png]] | Armor |
| [[https://github.com/YukiHaze/XXModding/blob/master/Ammo-Dragon.png]] | Dragon | | |

# Bowgun Stats

| Value | Recoil | Speed |
| ----- | ------ | ----- |
| 00 | Strongest | Very Slow |
| 01 | Strong | Slow |
| 02 | Moderate | Normal |
| 03 | Light | Fast |
| 04 | Weak | Very Fast |
| 05 | Very Weak | Super Fast |
| 06 | Weakest | Fastest |

