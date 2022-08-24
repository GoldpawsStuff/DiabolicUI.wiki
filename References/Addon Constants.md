These constants are available after DiabolicUI2 has been fully loaded and initialized.

It is adviced to only access them in DiabolicUI2 submodules, or after the player has entered the world.

### DiabolicUI2.Version
* **\<string\>** If downloaded from the CurseForge website or the app, this constant will contain the current addon version. If downloaded directly from GitHub, this will simply say "Development".

### DiabolicUI2.ClientPatch
* **\<string\>** The current WoW patch written out as a string.

### DiabolicUI2.ClientMajor
* **\<number\>** The major version number, referring to the current game expansion.

### DiabolicUI2.ClientMinor
* **\<number\>** The minor version number, referring to the current content patch.

### DiabolicUI2.ClientBuild
* **\<number\>** The current WoW client build.

### DiabolicUI2.IsClassic
* **\<boolean\>** 'true' if you're currently playing WoW Classic.

### DiabolicUI2.IsBCC
* **\<boolean\>** 'true' if you're currently playing WoW Burning Crusade Classic.

### DiabolicUI2.IsRetail
* **\<boolean\>** 'true' if you're currently playing the live retail version of WoW.

### DiabolicUI2.IsShadowlands
* **\<boolean\>** 'true' if you're currently playing WoW Shadowlands, or the 9.x patches on any realm. This is only useful when transitioning between expansions.

### DiabolicUI2.IsDragonflight
* **\<boolean\>** 'true' if you're currently playing WoW Dragonflight, or the 10.x patches on any realm.
