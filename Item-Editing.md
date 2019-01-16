Items are defined in:<br/>
`table/itemData.itm`<br/>

# Header

The header is 8 bytes long, the first 4 bytes are always:<br/>
`66 66 AA 41`<br/>
The next 4 bytes correspond to the total number of entries, including the first dummy entry:<br/>
`AF 0B 00 00 = 2.991 Entries`<br/>
Increase this value when you add new entries.

# Values

The following is a rundown of values for each entry, 44 bytes for each entry, in order:

| Length | Description |
| ------------- | ------------- |
| Unsigned Int | ID |
| Byte | Unknown Flag 1? |
| Unsigned Char | Rarity Level (0 = RARE-1) |
| Unsigned Char | Max in Pouch |
| Unsigned Short | Sort ID |
| Byte | Unknown |
| Byte | Unknown Flag 2? |
| Byte | Unknown Flag 3? |
| Flag | Consumable* |
| Byte | Unknown |
| Flag | Tradeable* |
| Byte | Unknown Flag 4 |
| Unsigned Char | Icon ID |
| Unsigned Char | Icon Color |
| Byte | Unknown |
| Unsigned Int | Sell Price |
| Unsigned Int | Buy Price |
| Unsigned Char | Material Value |
| Unsigned Short | Material Group 1 |
| Unsigned Short | Material Group 2 |
| Unsigned Short | Material Group 3 |
| Unsigned Short | Material Group 4 |
| Unsigned Short | Material Group 5 |
| Unsigned Short | Material Group 6 |
| Unsigned Short | Material Group 7 |
| Unsigned Short | Material Group 8 |

_*Needs confirmation_

# Color Values
| Hex | Dec | Color |
| ----- | ----- | ----- |
| 00 | 00 | White |
| 01 | 01 | Red |
| 02 | 02 | Green |
| 03 | 03 | Blue |
| 04 | 04 | Yellow |
| 05 | 05 | Purple |
| 06 | 06 | Light Blue |
| 07 | 07 | Orange |
| 08 | 08 | Pink |
| 09 | 09 | Lime |
| 0A | 10 | Gray |
| 0B | 11 | Brown |
| 0C | 12 | Teal |
| 0D | 13 | Dark Green |
| 0E | 14 | Dark Red |
| 0F | 15 | Dark Blue |
| 10 | 16 | Dark Purple |