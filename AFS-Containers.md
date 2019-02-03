# Monster Hunter 2
## File containers
- AFS00.afs: .adx music files
- AFS01.afs: .snp/.snd sound files
- AFS02.afs: .sfd movie files
- DATA.bin: multi-afs container with other game data; not sane

## DATA.bin
|Offset|Size (bytes)|Description|
|:---:|:---:|:----|
|0x00080000|0x17BE2800|afs container; sane|
|0x17C62800|0x007FF800|afs container; not sane|

### First afs container
Sane. Contains texture, model etc files. Also contains further afs containers.
- br_data.afs: Likely online-related stuff (HTML files); not sane
- em_cmd.afs: .hig files for monster behavior; sane
- mib.afs: .mib files for quest data; sane

### Seconds afs container
Not sane. Contains files with MWo3 header.

Credits: Vuze