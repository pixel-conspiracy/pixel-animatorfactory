# Pixel Animator Factory

A Unity 6 editor tool for 2D sprite animation (**Window › Animator Factory**):

- **Sprite Edition:** slice a sprite sheet into frames and create an animation clip from them.
- **Animator States:** pick a prefab and an Animator in its hierarchy, preview each state's keyframes, and create or update a state's clip from sprites.
- **Prefab Variants:** for every variant of a base prefab, build clips from the variant's sprite sheets and store an `AnimatorOverrideController` inside the variant, so all variants share one Animator.

It is editor-only and depends on `com.unity.2d.sprite`.

## Install

Use one of these:

- **Git submodule** (editable, for active development):
  ```
  git submodule add git@github.com:pixel-conspiracy/pixel-animatorfactory.git Packages/com.pixel.animatorfactory
  ```
- **Package Manager, from a version tag** (read-only):
  ```json
  "com.pixel.animatorfactory": "https://github.com/pixel-conspiracy/pixel-animatorfactory.git#1.0.0"
  ```

## Set up a project

1. **Configuration:** Assets › Create › Animator Factory › Configuration. Put the asset anywhere in `Assets/`; the window loads the first `Configuration` it finds, so keep only one per project.
   - `DefaultSourceSpritePath`: the folder with one sub-folder of sprite sheets per character (`<Base>/`), for example `Assets/Art/Characters/`.
   - `GeneratedClipsPath`: where generated clips go, one sub-folder per variant (`<Variant>/`).
   - `FallbackSpritesPath`: a folder with one `<Base>.png` per character, used for states that have no sheet.
   - `PrefabVariantsPath`: the folders searched for prefab variants.

   The folder paths end with `/`.
2. **Naming:** a sprite sheet belongs to the Animator state whose name ends the file name: `Knight_Idle.png` and `Idle.png` both feed the `Idle` state, and the longest matching state name wins. A variant's base name is the part before the first `_` (`Knight_Red` → `Knight`).
3. **Sample:** Package Manager › Pixel Animator Factory › Samples › *Pixel Art Sample* imports a base character with sheets, an Animator and two variants.

## Use from code

The window's services are public, so a project can run the same steps in batch (for example through `-executeMethod` in CI):

- `AnimatorFactoryWindow.LoadConfiguration()` and `AnimatorFactoryWindow.Configuration`;
- `PrefabVariantsEditionService.CreateAnimatorOverrideControllerAsSubAsset(originalAnimatorGameObject:, prefabVariant:)` and `FindOwnerState(spriteFileStem:, states:)`;
- `SpriteSheetSlicingService`, `AnimationClipGenerationService`, `AnimatorStateService`, `HierarchyService`.

Regenerating with unchanged sprites leaves no diff: an existing override controller is updated in place.

## Documentation

| Doc | For |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Package developers and agents: structure, rules, code style, releasing |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed per version |
