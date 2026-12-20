# AGENTS.md: Pixel Animator Factory

Instructions for anyone, human or agent, who changes this package. Using the tool is covered in [`README.md`](README.md).

## What this repo is

`com.pixel.animatorfactory` is an editor-only Unity 6 tool that turns sprite sheets into animation clips, Animator states and per-variant `AnimatorOverrideController`s. Games use it as a git submodule in `Packages/com.pixel.animatorfactory` or as a Package Manager git dependency. *Vampire Tactics* uses it for every unit: its own batch code (outside this package) regenerates unit animations in CI through the public services.

## Structure

```
Editor/                                     asmdef com.pixel.animatorfactory.editor (Editor only, rootNamespace AnimatorFactory, references Unity.2D.Sprite.Editor)
  Scripts/Window/                           AnimatorFactoryWindow (Window › Animator Factory, three tabs; LoadConfiguration, Configuration)
  Scripts/Controllers/                      AnimatorFactoryController: builds the tab contents
  Scripts/Core/Config/                      Configuration (ScriptableObject: source, clips, fallback and variant paths)
  Scripts/Core/Models, Services, Extensions, Helpers, UI/   shared models, sprite/animator analysis, UI Toolkit fields and selection lists
  Scripts/Tabs/SpriteEdition/               slicing a sheet (SpriteSheetSlicingService) and the grid overlay
  Scripts/Tabs/AnimatorStatesEdition/       prefab hierarchy, state preview, keyframes, clip generation (AnimationClipGenerationService, AnimatorStateService)
  Scripts/Tabs/PrefabVariantEdition/        variant list and PrefabVariantsEditionService (override controllers as sub-assets)
Samples~/PixelArtSample/                    importable sample (ignored by Unity until imported)
```

Each tab follows View / ViewModel / Service: views are UI Toolkit `VisualElement`s, view models hold state and raise events, services are static and do the asset work.

## Hard rules

- **Editor only.** Everything lives under `Editor/`; nothing ships in a player build.
- **No game code, paths or names.** Paths come from the `Configuration` asset in the host project. Project-specific batch flows (naming fixes, reports, CI entry points) belong in the game and call the public services.
- **Keep the public services stable.** Games call `AnimatorFactoryWindow.LoadConfiguration` / `Configuration`, `PrefabVariantsEditionService.CreateAnimatorOverrideControllerAsSubAsset` and `FindOwnerState` from batch code. A signature change is a major version.
- **Regeneration must be idempotent.** Unchanged sprites must leave no diff: update existing clips and override controllers in place, never delete and re-add them.
- **No `Configuration` asset in the package.** A second configuration in a project makes `LoadConfiguration` pick either one.
- **Keep GUIDs.** Never move or rename a file without its `.meta`; games reference the scripts and the asmdef by GUID. Every new file outside `Samples~/` needs a `.meta`; let Unity create it in a host project.
- **Keep the `AnimatorFactory` namespaces.**
- Never hand-edit Unity YAML (`.asset`, `.prefab`, `.controller`, `.anim`, `.meta`).
- **Don't add asmdefs** without being asked.

## Code style

Match the existing files.

- **Named arguments on every call**, BCL and Unity included.
- Never write `private`; private fields are `_camelCase`; interfaces start with `I`.
- `[SerializeField]` on its own line; `[field: SerializeField]` auto-properties for the configuration.
- Allman braces, 4-space indent, block-scoped namespaces.
- **No new comments.** Names carry the meaning.
- **Fail fast:** no silent fallbacks for required references. Log an error and stop when an asset the user picked is unusable.
- **No `??` or `?.` on `UnityEngine.Object`**: use `== null`.

## Testing

There are no automated tests yet. Before a release:
1. Import the *Pixel Art Sample* into a host project and run all three tabs on it.
2. Regenerate a variant twice and check that the second run leaves no diff in git.
3. If a game drives the tool from batch code, run that flow too (in *Vampire Tactics*: Tools › Unit Animations › Regenerate All).

A new test assembly needs the user's approval (see *Don't add asmdefs*).

## Developing

The package cannot be opened in Unity on its own. Work on it inside a host project, preferably as a submodule (`Packages/com.pixel.animatorfactory`), which Unity treats as an editable embedded package.

1. Branch inside the submodule (`git -C Packages/com.pixel.animatorfactory switch -c <branch>`).
2. Change the code, then check the Unity console for compile errors.
3. Test as above. Update `README.md` (behaviour, configuration, public API) and `CHANGELOG.md` (under *Unreleased*).
4. Commit and push in the package repo first. Then commit the new submodule pointer in the host repo.

Commit or push only when the person you work for asks.

## Releasing

1. Move the *Unreleased* entries in `CHANGELOG.md` under the new version and date.
2. Bump `version` in `package.json`, following SemVer: **patch** for fixes and docs, **minor** for features, **major** for a breaking change to the public services or the configuration.
3. Commit, tag the commit with the bare version number (`1.2.0`), and push the commit and the tag.
4. In each game, move the submodule to the tag (or update the `#<tag>` of the git dependency).
