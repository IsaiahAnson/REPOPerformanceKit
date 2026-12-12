# REPOPerformanceKit

REPOPerformanceKit is a client-side BepInEx 5 plugin for R.E.P.O. by Mentalize. It exposes Unity engine
switches (log filter, scene-load GC, max delta time, mipmap streaming, adaptive physics tick, layer cull
distances, FPS overlay) through one config file and the in-game REPOConfig page. It promises no FPS gain.
`README.md` lists exactly what each feature does; it must stay the complete and true list.

## Parts

- `src/Plugin.cs`: entry point. Binds the config, then starts each feature on its own.
- `src/Config/PerformanceConfig.cs`: every setting, its range and the clean-up of old settings.
- `src/Features/`: one file per feature, plus `RuntimeHost.cs` and `SceneWatcher.cs` shared helpers.
- `tools/make_package.py`: builds the Thunderstore zip in `dist/`.

## Commands

- Build: `dotnet build src -c Release` (NuGet only, no game files). CI runs this on every change to `src/`.
- Package: `python tools/make_package.py` (builds first; `--no-build` and `--readme-only` exist).
- There are no automated tests. Behaviour is checked in the game and in the BepInEx log.

## Rules for every change

1. **No game code is touched.** No Harmony, no reflection on R.E.P.O. classes, no reading or writing game
   state. Only the public Unity API. The one allowed reflection is BepInEx's `ConfigFile.OrphanedEntries`.
2. **Client-side, no network traffic.** Nothing replicates; no lobby needs the mod.
3. **Off means the game's own values.** Each feature listens for its settings changing. Turning it off puts
   back what the game had, and a value the game or another mod set in the meantime is left alone.
4. **Conservative defaults.** `EnableAdaptivePhysics` and `EnableCullDistanceBoost` default to false, and the
   cull `Multiplier` default 1.0 changes nothing. Adaptive physics only ever raises `Time.fixedDeltaTime`.
5. **Gameplay layers are never culled.** The cull override skips layers 0 to 7 and any layer named with
   `Player`, `Enemy`, `PhysGrab`, `StaticGrab` or `Cart`.
6. **Hands off what the game owns.** Never set `Application.targetFrameRate` or `QualitySettings.vSyncCount`;
   the game overwrites them. The log filter never drops or collapses warnings, errors or fatals.
7. **One feature failing stops nothing else.** Each starts inside its own `try`/`catch` in `Plugin.Start`.
8. **Keep the GUID** in `src/PluginInfo.cs`. It names the config file users already have. New number
   settings get a range so the REPOConfig page shows a slider.
9. **Versioning and packaging.** The version lives only in `version_number` in `manifest.json`. A release adds
   a `CHANGELOG.md` entry. `<!-- github-only:start/end -->` blocks must pair up with no thunderstore.io link
   outside them, and the manifest description stays at 250 characters or fewer; `make_package.py` checks both.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- A new or changed feature updates its entry in "What the DLL actually does" in `README.md`.
- Don't add a claim of better FPS to the README or manifest.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Name the rule a finding breaks, with the file and line.
- There are no tests here: ask how a behaviour change was checked in the game.
- Skip style and naming, and problems that were there before the pull request.
