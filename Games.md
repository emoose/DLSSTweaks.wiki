### Titles known to hopefully work with ForceDLAA:
- Dying Light 2
- Shadow of the Tomb Raider
- Judgment
- Lost Judgment
- Death Stranding
- Cyberpunk 2077
- Red Dead Redemption 2 (rename to `XInput9_1_0.dll`)
- Plague Tale Requiem
- Chernobylite (UE4)
- Ghostwire Tokyo (UE4)
- God of War
- Uncharted 4
- Horizon Zero Dawn
- Deathloop
- Ready Or Not (UE4)
- HITMAN 3
- Nioh 2 (`OverrideAutoExposure = 1` can be used to fix the graphics issues it has with DLSS3.1)
- FIST: Forged in Shadow Torch (UE4)
- Metro Exodus Enhanced Edition (may need rename to `XInput1_3.dll` or `XInput9_1_0.dll`)
- Assetto Corsa Competizione (UE4)
- Returnal (UE4)

UE4 games usually include two EXEs, one for the main game, and one that simply launches the main game - the DLL usually needs to be placed next to main game EXE. (normally found inside a `[gameName]\Binaries\Win64\` folder)

Some titles listed here might also have native DLAA support already, but you can still tweak scaling ratios/DLSS3.1 presets for those using DLSSTweaks.

### Titles that may have issues with DLAA:
- Mortal Shell
- Minecraft Bedrock Edition (DLAA causes screen cut in half - may have launch issues with 0.123.10+)
- Crysis 3 Remastered
- Monster Hunter Rise (game has native DLAA option, but forcing with ForceDLAA causes issues - the rest of DLSSTweaks tweaks should be fine)

Scaling & DLSS3.1 preset overrides may still work fine in the titles above.

If you try out any game that isn't mentioned here please let us know how it went on the [issue tracker](https://github.com/emoose/DLSSTweaks/issues)!