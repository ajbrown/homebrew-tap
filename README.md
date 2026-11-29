# ajbrown/homebrew-tap

Homebrew casks and formulae by A.J. Brown.

## Tart Runner

Run GitHub Actions jobs on your Mac in throwaway Tart VMs, alongside your other runners. [Website and docs](https://ajbrown.github.io/tart-runner/)

```bash
brew tap ajbrown/tap
brew trust --cask ajbrown/tap/tart-runner     # Homebrew 7+ loads third-party casks only once you trust them
brew install --cask ajbrown/tap/tart-runner
```

Then open **Tart Runner** from Applications to finish setup.

Update with `brew upgrade --cask tart-runner`. Uninstalling stops your runners first: `brew uninstall --cask tart-runner`, or add `--zap` to also remove settings, job history and logs.
