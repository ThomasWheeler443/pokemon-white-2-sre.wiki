# ROM Assets

(Note: This information comes from personal observations and may not be definitive.)

Assets in the Pokémon White 2 take on the following structure within the game's rom:
```
|-- a (See below for notes on this directory)
|-- banner.bin
|-- dl_rom
|   |-- child2_r_eng.srl
|   |-- child_r_eng.srl
|   |-- icon_b.char
|   |-- icon_b.plt
|   |-- icon_w.char
|   `-- icon_w.plt
|-- dwc
|   `-- utility.bin
|-- skb.narc
|-- soundstatus.narc
`-- swan_sound_data.sdat
```
(Note: For convenience, this project's extraction script also extracts `logo.bin` and `banner.bin` into the data directory)

### 'a' directory: # TO BE ADDED


### dl_rom: # TO BE ADDED

These files represent the gamedata transferred to other consoles using DS Download Play.

- **child_r_eng.srl** - Game dump of the software transferred for the "Memory Link" feature<sup>1</sup>.

- **child2_r_eng.srl** - Game dump of the software transferred for trading Pokémon between games<sup>1</sup>.

- **icon_ files** - There the icons for Pokémon Black and White 2. Likely transferred to other consoles during - ds download play. 

### dwc: # TO BE ADDED


### skb.narc: # TO BE ADDED


### soundstatus.narc: # TO BE ADDED


### swan_sound_data.sdat: # TO BE ADDED

***

### Footnotes:

<sup>1</sup> '.srl' is the official extension for DS Game Dumps, and are equivalent to '.nds' [1] 

***

### Citations:

[1] M. Korth, “GBATEK - GBA/NDS Technical Info,” problemkaputt.de, 2014. http://problemkaputt.de/gbatek.htm.

