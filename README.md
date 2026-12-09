# Skytrace releases

Binary packages only. No source code lives in this repository; it exists to serve the
update manifest that running copies of Skytrace poll, plus the archives it links to.

The program updates itself: open 检查更新 in the top bar and click 立即更新, so nothing
here has to be downloaded by hand. This repository is the fallback.

## 0.2.2

- Published: 2026-12-09T12:34:55Z
- Archive: [Skytrace-0.2.2-win64.zip](https://github.com/Yuki-Kitayama/Skytrace-releases/raw/main/files/Skytrace-0.2.2-win64.zip)
- Checksum: `83edca3176e4bbeec478b9ad6a87924e2d4ed603dac9934d005261733d4351b4`

- `version.json` is fetched once a day, or on demand from the 检查更新 button.
- `files/` holds the zips. Unpack the whole folder over an existing installation:
  the GUI loads `backend-cli-*.exe` from beside itself, so a partial copy breaks.
