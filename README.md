# Gram21 Homebrew tap

Homebrew casks by Gram21. It currently holds [SaiLoR](https://github.com/Gram21/SaiLoR), a tool for systematic literature reviews.

```sh
brew install --cask gram21/tap/sailor
```

This taps the repository and installs SaiLoR in one step. After that, `sailor` alone is enough for brew commands.

SaiLoR updates itself from inside the app. `brew upgrade --cask --greedy sailor` also works.
Uninstall with `brew uninstall --cask sailor`. `brew uninstall --zap --cask sailor` also removes the settings and `~/.sailor`.

SaiLoR is not signed with an Apple Developer ID. The cask clears the quarantine flag after
the install, so macOS opens the app without the "Open Anyway" steps.

`Casks/sailor.rb` is generated. The release workflow of Gram21/SaiLoR
(`scripts/ci/homebrew-cask.sh`, job `homebrew` in `.github/workflows/release.yml`) overwrites it for
every published release. Change the generator there, not this file.
