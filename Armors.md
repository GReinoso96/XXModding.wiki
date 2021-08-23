# Armor Files Locations
Armor Models and Textures can be found in `nativeNX\arc\player\com\m` for male armor and `nativeNX\arc\player\com\f` female armor , with each armor having its own folder with a different arc file for each piece. [Kiranico MHXX](https://mhxx.kiranico.com/en) and [MHGU](https://mhgu.kiranico.com/) can be used to identify the number of each armor by inspecting the page's elements and clicking on the armor's model in the page, much like the weapons.
![](https://i.imgur.com/7cFt18z.png)

Armor base stats can be found in a folder called table inside resident.arc inside NativeNX\loc\arc for MHGU, and NativeNX\arc for MHXX Switch ver.
The file is called armorSeriesData.7896B60A

# Armor Base Data file structure
Armor base data file have an 8 byte header. The first 4 bytes are `00 00 18 42`, and the remaining 4 are an in32 count. If you must add new armor, increase the count after doing so.

|Offset|Length|Description|
|---|---|---|
|+0|int32|ID/counter|
|+4|int16|Second ID/Counter, possibly sort ID?|
|+6|byte|unknown. Possibly helm existence flag|
|+7|byte|unknown. Possibly chest existence flag|
|+8|byte|unknown. Possibly arms existence flag|
|+9|byte|unknown. Possibly waist existence flag|
|+10|byte|unknown. Possibly legs existence flag|
|+11|int16|Model ID|
|+13|byte|unknown. Probably male equipable flag|
|+14|byte|unknown. Probably female equipable flag|
|+15|byte|Blade Master equipable flag|
|+16|byte|Gunner equipable flag|
|+17|int32|Cost|
|+21|int16|unknown, always zero. Cost might be int48? overkill much, capcom?|
|+23|byte|helm fire res|
|+24|byte|helm water res|
|+25|byte|helm thunder res|
|+26|byte|helm ice res|
|+27|byte|helm dragon res|
|+28|int16|helm skill 1 ID|
|+30|byte|helm skill 1 points|
|+31|int16|helm skill 2 ID|
|+33|byte|helm skill 2 points|
|+34|int16|helm skill 3 ID|
|+36|byte|helm skill 3 points|
|+37|int16|helm skill 4 ID|
|+39|byte|helm skill 4 points|
|+40|int16|helm skill 5 ID|
|+42|byte|helm skill 5 points|
|+43|int16|chest skill 1 ID|
|+45|byte|chest skill 1 points|
|+46|int16|chest skill 2 ID|
|+48|byte|chest skill 2 points|
|+49|int16|chest skill 3 ID|
|+50|byte|chest skill 3 points|
|+51|int16|chest skill 4 ID|
|+53|byte|chest skill 4 points|
|+55|int16|chest skill 5 ID|
|+57|byte|chest skill 5 points|
|+58|int16|arms skill 1 ID|
|+60|byte|arms skill 1 points|
|+61|int16|arms skill 2 ID|
|+63|byte|arms skill 2 points|
|+64|int16|arms skill 3 ID|
|+66|byte|arms skill 3 points|
|+67|int16|arms skill 4 ID|
|+69|byte|arms skill 4 points|
|+70|int16|arms skill 5 ID|
|+72|byte|arms skill 5 points|
|+73|int16|waist skill 1 ID|
|+75|byte|waist skill 1 points|
|+76|int16|waist skill 2 ID|
|+78|byte|waist skill 2 points|
|+79|int16|waist skill 3 ID|
|+81|byte|waist skill 3 points|
|+82|int16|waist skill 4 ID|
|+84|byte|waist skill 4 points|
|+85|int16|waist skill 5 ID|
|+87|byte|waist skill 5 points|
|+88|int16|legs skill 1 ID|
|+90|byte|legs skill 1 points|
|+91|int16|legs skill 2 ID|
|+93|byte|legs skill 2 points|
|+94|int16|legs skill 3 ID|
|+96|byte|legs skill 3 points|
|+97|int16|legs skill 4 ID|
|+99|byte|legs skill 4 points|
|+100|int16|legs skill 5 ID|
|+102|byte|legs skill 5 points|
|+103|byte|Rarity|
|+104|int16|number of upgrades|
|+106|byte|Base defense per piece|
|+107|byte|Unknown|
|+108|byte|Helm slot count|
|+109|byte|Chest slot count|
|+110|byte|Arms slot count|
|+111|byte|Waist slot count|
|+112|byte|Legs slot count|
|+113|byte|Unknwon|
|+114|byte|Unknwon|
|+115|byte|Unknwon|
|+116|byte|Unknwon|
|+117|byte|Unknwon|
|+118|byte|Unknwon|
|+119|byte|Unknwon|
|+120|byte|Unknown|
|+121|byte|Unknown|
|+122|byte|Unknown|
|+123|byte|Unknwon|
|+124|byte|Unknwon|
|+125|byte|Unknwon|
|+126|byte|Unknwon|
