
## Install

1. Download **sbtfix.zip** below, unzip it, and move `sbtfix.app` to `/Applications`.
2. The app isn't notarized, so macOS blocks it the first time. Try to open it once, then go to **System Settings → Privacy & Security**, scroll down, click **Open Anyway**, and click **Open** in the warning that comes back. Or run:
   ```sh
   xattr -dr com.apple.quarantine /Applications/sbtfix.app
   ```
3. Click **Allow** when macOS asks for Bluetooth access. The headphones icon appears in your menu bar.

Requires macOS 14 Sonoma or later. See the [compatibility table](https://github.com/htsecurity/sbtfix#compatibility) for supported models.

<img src="https://raw.githubusercontent.com/htsecurity/sbtfix/main/docs/screenshots/ambient-dark.png" alt="sbtfix menu" width="300">
