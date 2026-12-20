# Changelog

All notable changes to this package. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.0] - 2026-12-20

The package moved to the `pixel-conspiracy` organization as `com.pixel.animatorfactory` (`git@github.com:pixel-conspiracy/pixel-animatorfactory.git`), with the changes made while it was vendored in *Vampire Tactics*.

### Changed
- Package name `com.kamilkosowski.animatorfactory` → `com.pixel.animatorfactory`; assembly `com.animatorfactory.editor` → `com.pixel.animatorfactory.editor`. The asmdef GUID and every script GUID are unchanged, so references by GUID keep working; update references by assembly name.
- Requires Unity 6 and declares its dependency on `com.unity.2d.sprite`.
- Regenerating a variant updates its existing `AnimatorOverrideController` in place instead of deleting and re-adding it, so unchanged sprites leave no diff.
- A sprite sheet feeds the state whose name ends the file name (`<Base>_<State>` or `<State>`); the longest matching state name wins.
- `AnimatorFactoryWindow.LoadConfiguration()` and `PrefabVariantsEditionService.FindOwnerState()` are public for batch use.

### Added
- The *Pixel Art Sample* is listed in the Package Manager.
- `AGENTS.md` and `CLAUDE.md`.

### Removed
- The example `AnimatorFactoryConfiguration` inside the package. Create your own (Assets › Create › Animator Factory › Configuration); with two configurations in a project the window picked either one.

## [0.0.1] - 2025-08-14
### Added
- Initial release of Animator Factory
- Sprite sheet slicing functionality
- Animator state management
- Prefab variant creation tools

### Lacks
- All input fields validation
- Showing grid on sprite load in sprite sheet slicing windows
