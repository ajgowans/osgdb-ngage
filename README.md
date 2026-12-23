# Obscure Systems Games DB for MiSTer - Nokia N-Gage

**Local release candidate.** Archive member URLs are staged for future publication.

79 MMC images for the [official N-Gage MiSTer core](https://github.com/MiSTer-devel/NGage_MiSTer). The original preservation set contains 44 retail cards and 8 review builds. Original sector data matches the Aaru CICM archive MD5 and SHA-1 checksums, and card CID/CSD values are retained. The additional 27 images come from older FAT16 game collections or loose game archives and were rebuilt using the official card builder or standard MMC partitions, preserving and verifying all files. Two match the official card ID catalog; the remaining rebuilt cards have generated IDs and need launch testing. They include prototypes and mods, and their source data is separate. Firmware and writable system drives are provided independently. The additional collection now includes candidates for MLB Slam!, MotoGP, Pandemonium!, Puyo Pop, Puzzle Bobble VS and Tomb Raider, which were absent from the original card set. Gameplay testing and verification of the generated card IDs remain pending. Bluetooth multiplayer is unsupported by the core.

### Installation after publication

```ini
[ajgowans/osgdb-ngage]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-ngage/db/db.json.zip
```
