# ChartPulse Desktop

The ChartPulse desktop app for **Windows** and **macOS**. It is a small [Tauri](https://tauri.app) app that opens [chartpulse.io](https://chartpulse.io) in its own window — live market scanners, GEX levels, AI Scan, charts and the terminal.

## Download

Get the latest installer from [Releases](https://github.com/chartpulseio/chartpulse-desktop/releases/latest):

- **Windows:** `ChartPulse_x.y.z_x64-setup.exe`
- **macOS:** `ChartPulse_x.y.z_universal.dmg`

Also available on the [Microsoft Store](https://apps.microsoft.com/detail/9PB85KQWZN5J) and as an installable web app from chartpulse.io.

## Build

Releases are built automatically by GitHub Actions (`.github/workflows/release.yml`) when a `v*` tag is pushed. Locally: `npm install && npx tauri icon app-icon.png && npx tauri build`.

## Code signing

See [CODE_SIGNING.md](CODE_SIGNING.md).

## License

MIT — see [LICENSE](LICENSE). The ChartPulse name, logo and the chartpulse.io service are not covered by this license.
