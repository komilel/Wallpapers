# Wallpapers

A flat wallpaper collection designed for DankMaterialShell (DMS).

DMS 1.5 scans only the selected directory, not nested directories, so wallpaper
images remain together at the repository root. Non-image files such as this
README are ignored by DMS's wallpaper filter.

## Filename format

```text
<Collection>_<Description><Variant>.<ext>
```

- Use one primary collection prefix per wallpaper.
- Use `PascalCase` for the description after the underscore.
- Do not use spaces.
- Prefer descriptive variants such as `Closeup`, `Wide`, `Minimal`, or
  `Edited` over bare numeric suffixes.
- Order descriptions approximately as:
  `Character -> Action/Pose -> Setting -> Color/Atmosphere -> Variant`.
- Put known character names first so related wallpapers sort together.
- Do not add the resolution, orientation, `Wallpaper`, or file format to the
  description.
- Preserve the image's existing extension unless the image itself is converted.

Examples:

```text
Aenami_GirlWindowMoon.png
CG_GirlNocturnaMaidenViolet.png
COTE_Ayanokoji.jpg
ProjectKat_EndingWide.png
ZZZ_JaneOffice.png
```

## Collection precedence

Some wallpapers could fit multiple collections. Choose exactly one prefix with
this precedence:

1. Imported source collection
2. Known artist
3. AI-generated provenance
4. Known franchise, person, or project
5. Generic anime artwork
6. Generic non-anime artwork

For example, an Aenami image uses `Aenami_` rather than `Anime_`, and a wallpaper
from the MentalDisorders YouTube collection retains `YT_MD_` regardless of its
subject.

## Prefixes

| Prefix                | Meaning                                                        |
| --------------------- | -------------------------------------------------------------- |
| `Aenami_`             | Artwork by Aenami                                              |
| `Anime_Character_`    | Generic anime-style character-centric artwork                  |
| `Anime_Landscape_`    | Generic anime-style environment-centric artwork                |
| `Anime_Pixel_`        | Generic anime-style pixel artwork                              |
| `Anime_Scene_`        | Generic anime-style narrative or balanced scene artwork        |
| `Arch_`               | Arch Linux-themed anime artwork                                |
| `Avatar_`             | _Avatar: The Last Airbender_                                   |
| `BocchiTheRock_`      | _Bocchi the Rock!_                                             |
| `CG_`                 | AI-generated artwork, primarily generated with ChatGPT         |
| `COTE_`               | _Classroom of the Elite_                                       |
| `DarlingInTheFranxx_` | _Darling in the Franxx_                                        |
| `Firewatch_`          | _Firewatch_                                                    |
| `Frieren_`            | _Frieren: Beyond Journey's End_                                |
| `Geist_`              | I'm Geist artist/music collection                              |
| `Genshin_`            | _Genshin Impact_                                               |
| `HatsuneMiku_`        | Hatsune Miku                                                   |
| `Helltaker_`          | _Helltaker_                                                    |
| `HighSchoolDxD_`      | _High School DxD_                                              |
| `HK_`                 | _Hollow Knight_                                                |
| `HSR_`                | _Honkai: Star Rail_                                            |
| `KNY_`                | _Kimetsu no Yaiba / Demon Slayer_                              |
| `NF_`                 | NF / Nate Feuerstein                                           |
| `Nix_`                | Nix/NixOS                                                      |
| `OshiNoKo_`           | _Oshi no Ko_                                                   |
| `PerfectBlue_`        | _Perfect Blue_                                                 |
| `PetGirl_`            | _The Pet Girl of Sakurasou_                                    |
| `ProjectKat_`         | _Project Kat_                                                  |
| `Quintuplets_`        | _The Quintessential Quintuplets_                               |
| `RaG_`                | _Rent-a-Girlfriend_                                            |
| `Roshidere_`          | _Alya Sometimes Hides Her Feelings in Russian_                 |
| `RER_`                | _Resident Evil Requiem_                                        |
| `Series_BB_`          | _Breaking Bad_                                                 |
| `SpiritedAway_`       | _Spirited Away_                                                |
| `Suzume_`             | _Suzume_                                                       |
| `TokyoGhoul_`         | _Tokyo Ghoul_                                                  |
| `Wlp_`                | Non-anime artwork without a known artist, franchise, or source |
| `WutheringWaves_`     | _Wuthering Waves_                                              |
| `YT_MD_`              | MentalDisorders YouTube source collection                      |
| `YourName_`           | _Your Name_                                                    |
| `ZZZ_`                | _Zenless Zone Zero_                                            |

## Adding wallpapers

Before adding a file:

1. Select the highest-precedence applicable collection.
2. Give it a concise visual description using the rules above.
3. Search for the proposed basename and visually related variants.
4. Use a meaningful variant suffix when a related wallpaper already exists.
5. Place it directly in this directory so DMS can discover and cycle it.

Generic anime wallpapers must use one of the four cohesive fallback groups:
`Anime_Character_`, `Anime_Landscape_`, `Anime_Pixel_`, or `Anime_Scene_`.
