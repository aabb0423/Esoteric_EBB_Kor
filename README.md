Esoteric Ebb Korean Patch

Install
1. Extract this package into the game folder, or run install_patch.ps1 with the game folder path.
2. Required result files:
   - BepInEx\plugins\EsotericEbbTranslationLoader\EsotericEbb.TranslationLoader.dll
   - Esoteric Ebb_Data\StreamingAssets\TranslationPatch\translations.json
   - Esoteric Ebb_Data\StreamingAssets\TranslationPatch\runtime_lexicon.json
   - Esoteric Ebb_Data\StreamingAssets\TranslationPatch\fonts\NotoSansCJKkr-Regular.otf
   - Esoteric Ebb_Data\StreamingAssets\TranslationPatch\localizationtexts\UIElements.txt
   - Esoteric Ebb_Data\StreamingAssets\TranslationPatch\textassets\LL_ZombieCheck.txt
3. Run the game once.

Notes
- This package excludes source-text conflicts that cannot be resolved safely by the runtime loader.
- This package includes a bundled Korean font fallback for improved readability.
- This package can override static localization text tables such as menu/UI CSV resources.
- This package can also override extracted Ink/TextAsset JSON payloads by asset key.
- Check BepInEx\LogOutput.log after launch.
