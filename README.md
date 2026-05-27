# Alan's Homebrew Tap

Install apps from this tap with:

```bash
brew tap alan13367/tap
brew install --cask siliconpulse
```

## Casks

- `siliconpulse` - Minimal menu bar system monitor for macOS.

SiliconPulse is distributed without Apple notarization. On first launch, macOS may require right-clicking the app and choosing **Open**. If macOS reports the app is damaged, run:

```bash
xattr -cr /Applications/SiliconPulse.app
```
