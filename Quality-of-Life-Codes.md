# First Generation
### How to Use
If you're using other cheats, edit the gamecode.pnach (replace "gamecode" with the last code in the gametitle lines below) file inside the cheats folder of PCSX2, otherwise create a new one.

## Monster Hunter (PS2)
```
gametitle=Monster Hunter [SLPM_654.95] (J) [C2008A92]
//Raw Debloater
patch=1,EE,40354750,extended,00060001
patch=1,EE,3f800000,extended,00000000

//Rare-2 Custom Color (Blue, Green, Red, Alpha) Yellow: 00BDBB40
patch=1,EE,20354644,extended,00BDBB40
patch=1,EE,00354639,extended,00000009

//Rare-3 Custom Color (Blue, Green, Red, Alpha) Purple: 00331E20
patch=1,EE,20354648,extended,00331E20
patch=1,EE,0035463A,extended,0000000A

//Map scale 0.35
patch=1,EE,1012E358,extended,00003EB3
patch=1,EE,1012E360,extended,00003333
//Map X Pos further right
patch=1,EE,0012E33C,extended,000000F8

//Replace "Finding Raw Meat" (Village 1 Star)
patch=1,EE,D064D20D,extended,00000083
patch=1,EE,1064D20D,extended,000000XX

//Replace "Cooking Meat" (Village 1 Star)
patch=1,EE,D064D23D,extended,00000084
patch=1,EE,1064D23D,extended,000000XX

//Replace "Gathering Items" (Village 1 Star)
patch=1,EE,D064D26D,extended,00000085
patch=1,EE,1064D26D,extended,000000XX

//Replace "Combining Potions" (Village 1 Star)
patch=1,EE,D064D29D,extended,00000086
patch=1,EE,1064D29D,extended,000000XX

//Replace "Fishing" (Village 1 Star)
patch=1,EE,D064D2CD,extended,00000087
patch=1,EE,1064D2CD,extended,000000XX

//Change XX with the ID of the quest you want

gametitle=Monster Hunter [SLUS_208.96] (USA) [0EF16A99]
[QoL\Sort default to Yes]
Author=Yuzucchi
Description=Defaults sorting prompts to Yes
patch=1,EE,D05cc28A,extended,0000A043
patch=1,EE,205cc288,extended,A0400021
patch=1,EE,D05cbf0A,extended,0000A043
patch=1,EE,205cbf08,extended,A0400021
patch=1,EE,D05ccc6A,extended,0000A067
patch=1,EE,205ccc68,extended,A0600021
patch=1,EE,D05cd4b2,extended,0000A067
patch=1,EE,205cd4b0,extended,A0600021
patch=1,EE,D05cda7A,extended,0000A067
patch=1,EE,205cda78,extended,A0600021
patch=1,EE,D01199c6,extended,0000A047
patch=1,EE,201199c4,extended,A040000F
[QoL\Raw Debloater]
Author=Yuzucchi
Description=Makes weapons show their true Raw
patch=1,EE,4035DED0,extended,00070001
patch=1,EE,00000064,extended,00000000

//Roll to X
patch=1,EE,E0160020,extended,0056FAD0
patch=1,EE,1056FAD0,extended,00000040
patch=1,EE,1056f77c,extended,00000220
patch=1,EE,1056e3f4,extended,00000040
patch=1,EE,1056E39C,extended,00000040
patch=1,EE,1056DED4,extended,00000040
patch=1,EE,1056e0fc,extended,00000040
patch=1,EE,1056e18c,extended,00000040
patch=1,EE,1056e064,extended,00000040
patch=1,EE,1056dfac,extended,00000040
patch=1,EE,1056DD1C,extended,00000040
patch=1,EE,1056ddfc,extended,00000040
patch=1,EE,1056d394,extended,00000040
patch=1,EE,10574810,extended,00000040
//Wall Climb to O
patch=1,EE,1056FB98,extended,00000020
//Gather to O
patch=1,EE,1056FD14,extended,00000020
patch=1,EE,0056d464,extended,00000020
//Trade to O?
patch=1,EE,1056F5E8,extended,00000020
//Running
patch=1,EE,10572A34,extended,00000040
//Combos
patch=1,EE,1056d76c,extended,00000040
patch=1,EE,1056d95c,extended,00000040
patch=1,EE,1056da64,extended,00000040
patch=1,EE,1056d834,extended,00000040
```

## Monster Hunter G (PS2)
```
gametitle=Monster Hunter G [SLPM_658.69] (J) [29396A53]
//Raw Debloater
patch=1,EE,402B01D0,extended,00070001
patch=1,EE,00000064,extended,00000000

//HRP Reduction Disable
patch=1,EE,20526130,extended,3F800000
patch=1,EE,20526134,extended,3F800000
patch=1,EE,20526138,extended,3F800000
patch=1,EE,2052613C,extended,3F800000
```

## Monster Hunter G (Wii) Gecko Codes
```
[Raw Debloater]
0465EC80 00000064
0465EC84 00000064
0465EC88 00000064
0465EC8C 00000064
0465EC90 00000064
0465EC94 00000064
0465EC98 00000064
```

## Monster Hunter Freedom (EUR) ULES00318
```
_C1 Input Drop Fix
_L 0xD10DCFB6 0x00001460
_L 0x110DCFB6 0x00001060

_C1 Hold to Gather (Crouched)
_L 0xD10FB068 0x000004A4
_L 0x110FB068 0x000004A0

_C1 True Raw
_L 0x400F2B10 0x000B0001
_L 0x00000064 0x00000000

_C1 MAC Address Workaround
_L 0x01058D30 0x000000XX
_L 0x01058D31 0x000000XX
_L 0x01058D32 0x000000XX
_L 0x01058D33 0x000000XX
_L 0x01058D34 0x000000XX
_L 0x01058D35 0x000000XX

Change each XX with the characters from your PPSSPP MAC address.
Enable in village, save and then disable, the new MAC address will be saved for the character you're using.

_C1 SnS Debuff [EUR]
_L 0xD077ACB1 0x20000096
_L 0x0077ACB1 0x00000078

Changes the boost to sharpness and damage from 1.5 to 1.2 like it is in Dos
```

## Monster Hunter Freedom (USA) ULUS10084
```
_C1 Input Drop Fix [USA]
_L 0xD10DC1BE 0x00001460
_L 0x110DC1BE 0x00001060

_C1 Hold to Gather (Crouched)
_L 0xD10FA270 0x000004A4
_L 0x110FA270 0x000004A0

_C1 MAC Address Fix [USA]
_L 0x01057FB0 0x000000XX
_L 0x01057FB1 0x000000XX
_L 0x01057FB2 0x000000XX
_L 0x01057FB3 0x000000XX
_L 0x01057FB4 0x000000XX
_L 0x01057FB5 0x000000XX

Change each XX with the characters from your PPSSPP MAC address.
Enable in village, save and then disable, the new MAC address will be saved for the character you're using.

_C1 SnS Debuff [USA]
_L 0xD0779F31 0x20000096
_L 0x00779F31 0x00000078

Changes the boost to sharpness and damage from 1.5 to 1.2 like it is in Dos
```

## Monster Hunter Freedom (JPN) ULJM05066
```
_C1 Input Drop Fix [JPN]
_L 0xD10DB8CE 0x00001460
_L 0x110DB8CE 0x00001060

_C1 Hold to Gather (Crouched)
_L 0xD10F9988 0x000004A4
_L 0x110F9988 0x000004A0

_C1 MAC Address Fix [JPN]
_L 0x01057730 0x000000XX
_L 0x01057731 0x000000XX
_L 0x01057732 0x000000XX
_L 0x01057733 0x000000XX
_L 0x01057734 0x000000XX
_L 0x01057735 0x000000XX

Change each XX with the characters from your PPSSPP MAC address.
Enable in village, save and then disable, the new MAC address will be saved for the character you're using.

_C1 SnS Debuff [JPN]
_L 0xD07796B1 0x20000096
_L 0x007796B1 0x00000078

Changes the boost to sharpness and damage from 1.5 to 1.2 like it is in Dos
```

# Second Generation
## Monster Hunter 2 (JPN) SLPM_662.80
```
[Cheats\Raw Debloat]
author=YuzucchiNyan
description=Makes weapons show their true Raw.
patch=1,EE,404326C0,extended,000B0001
patch=1,EE,00000064,extended,00000000

[Cheats\No Crafting Cutscene]
author=YuzucchiNyan
description=Disables the unskippable cutscene that plays when you craft a piece of equipment.
patch=1,EE,D06c502A,extended,000024C2
patch=1,EE,006c5028,extended,24C20002

```
## Monster Hunter Freedom 2 (EUR) ULES00851
```
_C0 True Raw/Ele/Status
_L 0x0015A00F 0x00000000
_L 0x0015A026 0x00000000
_L 0x40112D04 0x000B0001  
_L 0x00000064 0x00000000
```
## Monster Hunter Freedom Unite (USA) ULUS10391
```
_C0 True Raw/Ele/Status
_L 0x001CF142 0x00000020
_L 0x001CF159 0x00000020
_L 0x4013ACDC 0x000B0001  
_L 0x00000064 0x00000000
```

# Third Generation
## Monster Hunter Tri (USA) Gecko Codes
```
[Raw Debloater]
045DCC50 00000064
045DCC54 00000064
045DCC58 00000064
045DCC5C 00000064
045DCC60 00000064
045DCC64 00000064
045DCC68 00000064
045DCC6C 00000064
045DCC70 00000064
```

## Monster Hunter 3U (3DS) (Should work on EUR and USA).
Code by Chantox.
```
[Raw Unbloat]
C0000000 0000000D
10BA2BF8 00000064
DC000000 00000004
D1000000 00000000

[Base Def to 1]
208f2fc0 00000001
208ec7b8 00000001
```
## Monster Hunter 3U (Wii U)
By chantox.
Visit [this page.](https://github.com/chantox1/MH3U-WiiU-Patcher), cemu doesn't currently support cheats.
```
Bloat values can be found at 0x1017C13C.
```
# Fourth Generation
## Monster Hunter 4U USA and EUR 1.1
By Chantox.
```
[Raw Unbloat]
C0000000 0000000F
10ED24A0 00000064
DC000000 00000004
D1000000 00000000
```

# Credits
* IncognitoMan for telling me what to look for.
* Chantox for the 3U 3ds and 4U codes.