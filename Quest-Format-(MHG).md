| Byte | Description |
| --- | --- |
| 0x00 | Always seems to be 0x48, likely safe to use as an identifier |
| 0x04 | Unknown, points to values after quest strings |
| 0x08 | Address of Supply definitions |
| 0x0C | Address of Reward definitions |
| 0x10 | Address of Objective definitions |
| 0x14 | Small Monsters Address |
| 0x18 | Large Monsters Address |
| 0x1C | Unknown |
| 0x20 | Unknown |
| 0x24 | Unknown |
| 0x28 | Unknown |
| 0x2C | Unknown |
| 0x30 | Address to strings for quest progress |
| 0x34 | Unknown |
| 0x38 | Unknown, may be HRP |
| 0x3C | Unknown, HRP deduction? |
| 0x40 | Unknown, always 0x64? |
| 0x44 | Unknown |
| 0x48 | Unknown |
| 0x4C | Quest Fee in Zenny |
| 0x50 | Quest Reward in Zenny |
| 0x54 | Amount of Zenny lost with each faint |
| 0x58 | Time Limit, divide this value by 1800 to get it in Minutes |
| 0x5C | Quest Location |
| 0x60 | Address to quest strings |
| 0x64 | Unknown, always 0x0000 |
| 0x66 | Quest ID |

## Supplies Format

| Byte | Description |
| --- | --- |
| 0x00 | Item ID for Slot 1 |
| 0x02 | Amount of Item in Slot 1 |
| 0x04 | Item ID for Slot 2 |
| 0x06 | Amount of Item in Slot 2 |
| ... | And so on, until FFFF |

## Rewards Format

### Pointers to Addresses

| Byte | Description |
| --- | --- |
| 0x00 | Unknown, always 0x0080? |
| 0x02 | Unknown, always 0 |
| 0x04 | Address to Main Reward Table |
| ... | Extra Rewards |
| 0x08 | Unknown, Reward ID 1? |
| 0x0A | Unknown, always 0 |
| 0x0C | Address to Extra Reward Table 1 |
| ... | And so on, until FFFF |

### Reward Tables

| Byte | Description |
| --- | --- |
| 0x00 | Item 1 Chance |
| 0x02 | Item 1 ID |
| 0x04 | Item 1 Amount |
| 0x06 | Item 2 Chance |
| 0x08 | Item 2 ID |
| 0x0A | Item 2 Amount |
| ... | And so on, until FFFF |