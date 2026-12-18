# Plutonium T6 mod

Ports of the Modern Warfare 3 ACR 6.8 and some Black Ops 1 weapons into **Black Ops II** (Plutonium T6)
multiplayer.

> **Status: WIP and currently not being developed.** This was a two-person project and my
> friend I was working on it with has left the scene, so don't expect updates. It works, but it's not finished.

## Showcase

| ACR 6.8 | Commando |
| --- | --- |
| ![ACR 6.8 with ACOG](showcase/acr.webp) | ![Commando with reflex](showcase/commando.webp) |

| All reticles work on the custom attachment models | Dual wield M1911 |
| --- | --- |
| ![Reflex reticle](showcase/reticles.webp) | ![Dual wield M1911](showcase/m1911-dw.webp) |

## The weapons

| Gun | From | Class | Attachments |
| --- | --- | --- | --- |
| ACR 6.8 | MW3 (IW5) | Assault rifle | reflex, holo, ACOG, steady aim |
| Commando | BO1 (T5) | Assault rifle | reflex, ACOG, steady aim |
| M1911 | BO1 (T5) | Pistol | steady aim, dual wield |
| M60 | BO1 (T5) | LMG | steady aim |

## Repo layout

- `weapons/` - weapon definitions
- `xanim/` - weapon animations
- `attachmentunique/` - attachment variants
- `model_export/`, `xmodel/` - models and xmodel setup
- `materials/`, `camo/` - materials and camos
- `images/` - textures
- `sound/`, `soundbank/` - weapon sounds and aliases
- `mp/statstable.csv` - stats/CAC rows
- `english/localizedstrings/` - display names and descriptions
- `ui_mp/t6/menus/checkclasses.lua` - CAC save patch
- `zone_source/` - zone files used to link the mod

## Linking the mod

You need [OpenAssetTools](https://github.com/Laupetin/OpenAssetTools) to build this mod.

You'll need to load some T6 Fast Files with the `--load` argument when running the OAT Linker.
The techsets and some other T6 assets the mod depends on are not shipped with this source.

Put the generated `mod.ff` and the `sabl/sabs` sound files in `%LOCALAPPDATA%\Plutonium\storage\t6\mods\mp_<NAME-OF-THE-MOD>`.

Then, in the Plutonium T6 console:
`loadmod mp_<NAME-OF-THE-MOD>`.

You must put the `.iwi` textures from the `images/` folder to an `.iwd` archive in the Plutonium T6 mod folder.