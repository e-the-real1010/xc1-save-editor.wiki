The save file consists of 12 sections, each containing a collection of related data. Each section contains a checksum in the header computed using CRC-16 (polynomial: 1 + x<sup>2</sup> + x<sup>15</sup> + x<sup>16</sup>)

| Section Name | Start (inclusive) | Stop (Exclusive) | Checksum (16 bits) | Data                                                                    |
|--------------|-------------------|------------------|--------------------|-------------------------------------------------------------------------|
| THUM         | 00020             | 09CA0            | 0001E              | Save thumbnail in load screen                                           |
| FLAG         | 0A030             | 0B244            | 0A02E              | Game/Field flags, quest data, visited locations, menu permissions (WIP) |
| GAME         | 0B260             | 11E88            | 0B25E              | Field and player data (WIP)                                             |
| TIME         | 11EB0             | 11EBC            | 11EAE              | In-game time data                                                       |
| PCPM         | 11EE0             | 11F14            | 11EDE              | Player Character Position Metadata                                      |
| CAMD         | 11F30             | 11F40            | 11F2E              | Camera Metadata                                                         |
| ITEM         | 11F60             | 24080            | 11F5E              | Inventory                                                               |
| WTHR         | 24090             | 240A0            | 2408E              | Weather                                                                 |
| SNDS         | 240C0             | 240D0            | 240BE              | Sound Data? (snd->sound) Not sure what is stored here                                    |
| MINE         | 240F0             | 24474            | 240EE              | Ether mine cooldowns                                                    |
| TBOX         | 244A0             | 246D4            | 2449E              | Treasure box data                                                 |
| OPTD         | 248B0             | 248F0            | 248AE              | System options                                                          |