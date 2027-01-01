<div align="center">
  <img src="https://raw.githubusercontent.com/Aaryanverma/inkrail/main/docs/assets/inkrail-app-icon.png" width="72" alt="" />
  <h1>Inkrail for Mac</h1>
  <p>The Homebrew tap for <a href="https://aaryanverma.github.io/inkrail/">Inkrail</a>, a free, offline typewriter.<br />
  Keep a journal, draft a story, or write a letter. Your writing stays on your Mac.</p>
  <p>
    <a href="https://github.com/Aaryanverma/inkrail">App repository</a> ·
    <a href="https://github.com/Aaryanverma/inkrail/releases">Releases</a> ·
    <a href="Casks/inkrail.rb">View the cask</a>
  </p>
</div>

## Install

You’ll need [Homebrew](https://brew.sh/) and macOS 13 Ventura or later. Inkrail runs on both Apple silicon and Intel Macs.

For a new installation, run both commands in Terminal. If you already use Homebrew for Inkrail, [check which tap you have](#switch-from-the-old-tap).

```sh
brew tap aaryanverma/inkrail
brew install --cask aaryanverma/inkrail/inkrail
```

Homebrew downloads `Inkrail.zip` from GitHub Releases and verifies its SHA-256 checksum against the [cask](Casks/inkrail.rb).

### First launch

Open Inkrail from Applications. Inkrail is not notarized. If macOS blocks it and you trust the download, go to **System Settings → Privacy & Security** and choose **Open Anyway** for Inkrail. [Read Apple’s guide](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).

## Update

```sh
brew update
brew upgrade --cask aaryanverma/inkrail/inkrail
```

## Switch from the old tap

The original tap downloaded the entire Inkrail source repository. The new tap uses the same name, so check where Homebrew gets updates.

```sh
brew tap-info aaryanverma/inkrail
```

If the **From** line contains `homebrew-inkrail`, you’re already using this tap.

If it points to `Aaryanverma/inkrail.git`, quit Inkrail and run the commands below once. They remove the old tap and reinstall the app through this repository. Your [writing library](https://github.com/Aaryanverma/inkrail/blob/main/docs/STORAGE.md) stays in place.

```sh
brew uninstall --cask aaryanverma/inkrail/inkrail &&
  brew untap aaryanverma/inkrail &&
  brew tap aaryanverma/inkrail &&
  brew install --cask aaryanverma/inkrail/inkrail
```

## Uninstall

Quit Inkrail, then run both commands to remove the app and tap. Your writing stays on your Mac.

```sh
brew uninstall --cask aaryanverma/inkrail/inkrail
brew untap aaryanverma/inkrail
```

---

[Installation issues](https://github.com/Aaryanverma/homebrew-inkrail/issues) · [App issues](https://github.com/Aaryanverma/inkrail/issues) · [Homebrew tap trust](https://docs.brew.sh/Tap-Trust) · [MIT license](LICENSE)
