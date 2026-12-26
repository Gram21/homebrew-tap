# Gram21 Homebrew tap

Homebrew casks by Gram21.

| Cask | App | Install |
|---|---|---|
| `sailor` | [SaiLoR](https://github.com/Gram21/SaiLoR), a tool for systematic literature reviews | `brew install --cask gram21/tap/sailor` |
| `annowltate` | [annowltate](https://github.com/Gram21/annowltate), a PDF reader and editor (Apple silicon) | `brew install --cask gram21/tap/annowltate` |

The install command taps the repository and installs the app in one step.
After that, the cask name alone is enough for brew commands.

Both apps update themselves from inside the app. `brew upgrade --cask --greedy <cask>` also works.
Uninstall with `brew uninstall --cask <cask>`. Add `--zap` to remove settings and app data.

The apps are not signed with an Apple Developer ID. Each cask clears the quarantine flag after
the install, so macOS opens the app without the "Open Anyway" steps.

The files in `Casks/` are generated. The release workflow of each app overwrites its cask for
every published release. Change the generator in the app repository, not the cask file.

| Cask | Generator | Workflow |
|---|---|---|
| `sailor` | `scripts/ci/homebrew-cask.sh` in Gram21/SaiLoR | job `homebrew` in `release.yml` |
| `annowltate` | `scripts/ci/homebrew-cask.sh` in Gram21/annowltate | `homebrew.yml` |
