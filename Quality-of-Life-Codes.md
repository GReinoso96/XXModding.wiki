# First Generation
### How to Use
If you're using other cheats, edit the gamecode.pnach (replace "gamecode" with the last code in the gametitle lines below) file inside the cheats folder of PCSX2, otherwise create a new one.

## Monster Hunter (PS2)
```
gametitle=Monster Hunter [SLPM_654.95] (J) [C2008A92]
//Raw Debloater
patch=1,EE,40354750,extended,00060001
patch=1,EE,3f800000,extended,00000000

gametitle=Monster Hunter [SLUS_208.96] (USA) [0EF16A99]
//Raw Debloater
patch=1,EE,4035DED0,extended,00070001
patch=1,EE,00000064,extended,00000000

gametitle=Monster Hunter [SLES_527.07] (EUR) [6E8BAF03]
//Raw Debloater
patch=1,EE,403201A0,extended,00070001
patch=1,EE,00000064,extended,00000000
```

## Monster Hunter G (PS2)
```
gametitle=Monster Hunter G [SLPM_658.69] (J) [29396A53]
//Raw Debloater
patch=1,EE,402B01D0,extended,00070001
patch=1,EE,00000064,extended,00000000
```

# Second Generation
## Monster Hunter 2 (PS2)
```
gametitle=Monster Hunter 2 [SLPM_662.80] (J) [2F0E94A1]
//Raw Debloater
patch=1,EE,404326C0,extended,000B0001
patch=1,EE,00000064,extended,00000000
```

# Third Generation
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
No code yet.
```
Bloat values can be found at 0x1017C13C.
```

# Credits
* IncognitoMan for telling me what to look for.
* Chantox for the 3U 3ds code.