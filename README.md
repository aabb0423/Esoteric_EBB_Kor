# Esoteric Ebb Korean Patch Full Package

## What This Package Includes
- Full BepInEx runtime for this game
- Translation loader plugin
- Korean patch data
- Bundled Korean font fallback
- dotnet runtime files required by the current BepInEx setup

## Install
1. Close the game completely.
2. Extract this zip file.
3. Copy every file and folder from the extracted package into the game folder.
4. Allow overwrite when prompted.
5. Launch the game once.

Target game folder example:
- C:\Program Files (x86)\Steam\steamapps\common\Esoteric Ebb

## Included Root Files
- .doorstop_version
- doorstop_config.ini
- winhttp.dll
- dotnet\...
- BepInEx\...
- Esoteric Ebb_Data\StreamingAssets\TranslationPatch\translations.json
- Esoteric Ebb_Data\StreamingAssets\TranslationPatch\fonts\NotoSansCJKkr-Regular.otf
- Esoteric Ebb_Data\StreamingAssets\TranslationPatch\localizationtexts\*.txt

## Verify
1. Start the game.
2. Open:
   - BepInEx\LogOutput.log
3. Confirm lines similar to:
   - Loaded translation file:
   - EsotericEbb Translation Loader loaded.

## Uninstall
Delete or restore these:
- .doorstop_version
- doorstop_config.ini
- winhttp.dll
- dotnet
- BepInEx
- Esoteric Ebb_Data\StreamingAssets\TranslationPatch\translations.json
- Esoteric Ebb_Data\StreamingAssets\TranslationPatch\build_report.json

If you already had your own BepInEx setup, restore your previous files instead of deleting blindly.

## Notes
- This is the easiest distribution format because the user does not need to install BepInEx separately.
- Logs and caches are not included.
