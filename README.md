# Tatamio — Homebrew tap

[Tatamio](https://tatamio.app) is a native window manager for macOS: snap zones you draw
yourself, automatic tiling, workspaces per monitor, and a memory that puts every window back
where it belongs.

## Install

```sh
brew tap folivaresrios/tatamio
brew trust --cask folivaresrios/tatamio/tatamio
brew install --cask tatamio
```

The one-time `brew trust` is Homebrew's own policy for taps outside its core repositories; it
is not specific to Tatamio.

Requires macOS 13 Ventura or later. The app is signed and notarized.

## Update

```sh
brew upgrade --cask tatamio
```

Tatamio also updates itself from inside the app; both paths end on the same build.

## Uninstall

```sh
brew uninstall --cask tatamio
```

Add `--zap` to also remove your configuration and placement memory.

## More

- Documentation: <https://tatamio.app/docs>
- Release notes: <https://tatamio.app/release-notes>
- Prefer not to use Homebrew? Download the DMG from <https://tatamio.app>.
- Questions: <support@tatamio.app>
