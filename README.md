# Homebrew Tap for OmniVault

Official Homebrew tap for [OmniVault](https://github.com/NightKnight24/OmniVault), the native macOS Apple Silicon retro gaming preservation hub.

## Installation

To install OmniVault via Homebrew:

```bash
brew tap NightKnight24/omnivault
brew install --cask omnivault
```

## Updating

```bash
brew update
brew upgrade --cask omnivault
```

## Uninstalling

To remove the application and all local OmniVault settings, catalog database, caches, and saved state:

```bash
brew uninstall --cask omnivault --zap
```

(Omit `--zap` if you want to keep `~/Library/Application Support/OmniVault`, caches, and preferences.)

## License

OmniVault is licensed under the [MIT License](https://github.com/NightKnight24/OmniVault/blob/main/LICENSE).
