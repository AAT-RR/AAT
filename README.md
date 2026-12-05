# AAT Pro — Audio Analysis Tool for Windows and macOS

**Latest version: 1.7.1 (Windows and macOS)** · [Website](https://aat-rr.github.io/AAT/) · [User Guide](https://aat-rr.github.io/AAT/guide/how_to_use.html) · [All releases](https://github.com/AAT-RR/AAT/releases)

AAT Pro is a desktop application for recording, viewing and analysing audio for acoustic engineering, product validation and production-line testing. Load or record a WAV file, pick a channel, and every chart, meter and analysis tool works on that signal.

![AAT Pro main window](https://aat-rr.github.io/AAT/guide/images/main_window.png)

## Download

| File | Choose it when |
|---|---|
| [`AAT_Pro_Setup_1.7.1.exe`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.7.1/AAT_Pro_Setup_1.7.1.exe) — Windows installer | You can install software on the PC (26.3 MB) |
| [`AAT_Pro_Portable_1.7.1.zip`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.7.1/AAT_Pro_Portable_1.7.1.zip) — Windows portable | The PC is locked down, or you want to run from a USB drive. Unzip and run (30.6 MB) |
| [`AAT_Pro_1.7.1_macOS26_arm64.dmg`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.7.1/AAT_Pro_1.7.1_macOS26_arm64.dmg) — Mac | Apple silicon (M1 or newer), macOS 26 or newer (46.8 MB) |
| [`AAT_Pro_1.7.1_macOS26_arm64_portable.zip`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.7.1/AAT_Pro_1.7.1_macOS26_arm64_portable.zip) — Mac portable | Same Mac, without moving the app into Applications. Run the included `First_Run.command` (42.8 MB) |

The two Windows files contain the same program; you only need one. Windows 10 or 11, 64-bit, no administrator rights needed. The Mac version is not signed with an Apple developer certificate, so the first start needs one extra step — see the [Mac first-start instructions](https://aat-rr.github.io/AAT/#mac-first-run).

Checksums (SHA-256) and step-by-step install instructions are on the [website](https://aat-rr.github.io/AAT/#install).

## What AAT Pro does

- **Load, record and play** WAV files; multi-channel recordings (16 channels and more), dragged in as files or whole folders.
- **Analyse** with FFT, spectrogram, THD, Rub & Buzz, tonal noise (Tonal Teams), histogram, waveform statistics and more.
- **Compare channels and files** — Tonal Noise and Scan Test work on several channels or files at once, with PASS/FAIL tables.
- **Phase and delay** — Intel Channel Phase, Multichannel Check (delay, polarity, microphone position, channel matching, room RT60), and Locate Speaker.
- **Production checks** — Band Check, Scan Test and Stimulus Response Test, a golden reference for delay checks, and Audio Precision step tables (CSV).
- **Design simulators** — Isolation Chamber Sim and DOA Phase Budget Sim. These are estimates, not product data.
- **Reports** — save plots as images, data as CSV, and several results as one PDF.

## What's new in 1.7.1

- **Scan Test**: a short noise before or after a stepped sweep is no longer counted as a step; new **Ignore at Start** setting.
- **macOS** moves from 1.6.2 straight to 1.7.1 and includes everything listed under 1.7.0, apart from the Windows folder layout.

## What's new in 1.7.0

- **Charts and 3D views** are drawn by AAT Pro's own code; Qt Charts and Qt Data Visualization are no longer part of the program.
- **Windows program folder**: libraries in `runtime\`, Qt plugins in `plugins\`. Keep the portable folder together.
- **Export Report**: Band Check and Multichannel Check pages, Select All / Select None, long results continue on more pages.
- **Fixes**: automatic chart range holds all data; Edit Settings table rows are sized correctly.

## What's new in 1.6.2

- **Plot FFT, Averaged STFT**: Start and End sliders for the analysed time range, with two draggable lines on the waveform.
- **macOS** moves from 1.5.9 straight to 1.6.2 and gets everything listed under 1.6.0, 1.6.1 and 1.6.2.

## What's new in 1.6.1

- **Realtime Spectrum**: set the vertical axis with **dB Min** and **dB Max** (default -100 to 0); remembered, **Reset Range** restores the default.
- **Fix**: pressing Enter in a Realtime Spectrum number box no longer starts a calibration.

## What's new in 1.6.0

- **Tools > Band Check**: OK/NG judging of the peak or the area (energy sum) in frequency bands; limits learned from good parts, batch judging of WAV files, limits per product as CSV.
- **Plot FFT**: order analysis at constant speed (enter the RPM), phase spectrum for one, two or many channels with an Averaged STFT mode, a time slider and Copy Image.
- **Update notice**: reads `version.json` from the website at most once a day, or on **Help > Check for Updates**; downloads nothing and can be switched off.
- **Fixes**: tick boxes visible on the dark theme; files with non-English names can be opened and saved (Windows 10 1903 or later).

## What's new in 1.5.9

- **Tools > Multichannel Check** is one scrollable page, with a *How to use* button and a detailed manual.
- **Golden reference** for production checks: PASS/FAIL per channel against a known-good unit, with your own tolerance.
- **Locate the speaker** from measured delays and microphone coordinates.
- **Design > DOA Phase Budget Sim**: new Estimators tab (GCC-PHAT, SRP-PHAT, multi-source EDM and more).
- **Isolation Chamber Sim**: micro-perforated panel layer and a double-panel cross-check.
- **Help > How to Use**: English video tours of the Tools menu, the Isolation Chamber Sim and the DOA Phase Budget Sim.

Full history: [version history on the website](https://aat-rr.github.io/AAT/#history).

## Free trial and license

AAT Pro is free to use for 365 days from the first start on a PC. Enter a license key via **Help → Enter License Key**. License keys work on both Windows and macOS.

For a license key, questions or bug reports, contact Renee at [reneeaat@gmail.com](mailto:reneeaat@gmail.com). When reporting a problem, please include the AAT Pro version (**Help → About AAT Pro**) and, if possible, the log (**Edit → Save All Logs to File…**).

## Open-source software

AAT Pro uses the Qt libraries under the GNU Lesser General Public License, version 3: Qt 6.11.1 in the Windows version (from 1.7.0) and Qt 6.12.0 in the Mac version (from 1.7.1). Details, including how to replace the libraries and where to get their source code, are in the [Open-source software section of the website](https://aat-rr.github.io/AAT/#open-source), the [Windows third-party notices](https://aat-rr.github.io/AAT/guide/third_party_notices.html) and the [Mac third-party notices](https://aat-rr.github.io/AAT/guide/third_party_notices_mac.html).

Qt source code: [qtbase 6.11.1](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtbase-everywhere-src-6.11.1.tar.xz), [qtsvg 6.11.1](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtsvg-everywhere-src-6.11.1.tar.xz), [qtimageformats 6.11.1](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtimageformats-everywhere-src-6.11.1.tar.xz), [qtbase 6.12.0](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qtbase-everywhere-src-6.12.0.tar.xz), [qtsvg 6.12.0](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qtsvg-everywhere-src-6.12.0.tar.xz)

## Classic AAT (older version)

The original Audio Analysis Tool (Windows 32-bit, and the older Intel Mac build) is kept for reference. It is no longer developed; use AAT Pro for new work.

- Download: [`AAT.exe`](https://github.com/AAT-RR/AAT/releases/download/Window_OS/AAT.exe) (Windows, latest classic build)
- Samples: [Python sample code](https://github.com/AAT-RR/AAT/releases/download/Window_OS/sample_code_tonal_noise.py) · [sample WAV](https://github.com/AAT-RR/AAT/releases/download/Window_OS/5k_tonal.wav)
- Full description, command-line usage and `aat.ini` settings: [classic AAT page](https://aat-rr.github.io/AAT/classic.html)

3 year key: github-2Tl-2jt-68765384dbbd5f36, expired date: 11/2/2028
