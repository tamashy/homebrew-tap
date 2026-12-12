# tamashy/homebrew-tap

Homebrew formulae and casks for [tamashy](https://github.com/tamashy)'s tools.

```sh
brew install tamashy/tap/eavesdrop
brew install --cask tamashy/tap/unbutton
```

| Name | Type | What it is |
|------|------|------------|
| [eavesdrop](https://github.com/tamashy/eavesdrop) | formula | Records what plays on your computer plus your microphone into one compact Opus file. macOS (Apple Silicon + Intel) and Linux. |
| [unbutton](https://github.com/tamashy/unbutton) | cask | Switch your monitor's input (USB-C, HDMI, DisplayPort) with a hotkey instead of the monitor's button. A menu bar app plus an `unbutton` command. macOS (Apple Silicon + Intel). |

Update with `brew upgrade eavesdrop` or `brew upgrade --cask unbutton`. Both are
updated automatically when a new version is released.

Homebrew only loads packages from third-party taps you trust. Installing by the
full name, as above, trusts just that package. If you `brew tap tamashy/tap` first
and want to use short names, run `brew trust --cask tamashy/tap/unbutton`
(or `brew trust --formula tamashy/tap/eavesdrop`) once.
