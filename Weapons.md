# Weapon IDs

|ID|Weapon|
|:-:|---|
|00 | Greatsword|
|01 | Sword and Shield|
|02 | Hammer|
|03 | Lance|
|04 | Bowgun|
|07 | Long Sword|
|08 | Switch Axe|
|09 | Gunlance|
|10 | Bow|
|11 | Dual Blades|
|12 | Hunting Horn|
|13 | Incest Glaive|
|14 | Charge Blade|
|15 | Cat|



Thanks to Jeck95 for helping document those.

# Weapon Files Locations

Weapon Models, Textures, and sounds can be found in `nativeNX\arc\weapon`, with each weapon type having its own folder. [Kiranico MHXX](https://mhxx.kiranico.com/en) and [MHGU](https://mhgu.kiranico.com/) can be used to identify the number of each model by inspecting the page's elements and clicking on the weapon's model in the page.
![](https://i.imgur.com/7cFt18z.png)

Weapon base stats can be found in a folder called table inside resident.arc inside NativeNX\loc\arc for MHGU, and NativeNX\arc for MHXX Switch ver.

# Weapon Base Data file structure
Like most files in MHXX, weapon base data files have an 8 byte header, the first four bytes of which are `9A 99 99 3F` and the remaining bytes are an entry count, so adjust the entry count if you add or remove entries (not recommended).

Each weapon type has its own slightly different structure after that, and they are:

## GreatSword

The file is weapon00BaseData, and it has 33 bytes per entry after the 8 bytes header

|Offset|Length|Description|
|---|---|---|
|+0|int32|ID\counter|
|+4|int16|Model or sound|
|+6|int16|Model or sound|
|+8|byte|unknown|
|+9|byte|unknown|
|+10|byte|unknown|
|+11|byte|unknown|
|+12|int32|Cost|
|+16|byte|unknown|
|+17|byte|element/status 00=none
01=fire
02=water
03=thunder
04=dragon 
05=ice
06=poison
07=paralysis
08=sleep
09=blast|
|+18|byte|unknown|
|+19|byte|unknown|
|+20|byte|unknown|
|+21|byte|Deviant weapon flag|
|+22|byte|Seregios weapon flag|



