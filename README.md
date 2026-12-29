# AAT Pro — Audio Analysis Tool for Windows and macOS

**Latest version: 1.9.9 (Windows and macOS)** · [Website](https://aat-rr.github.io/AAT/) · [User Guide](https://aat-rr.github.io/AAT/guide/how_to_use.html) · [All releases](https://github.com/AAT-RR/AAT/releases)

AAT Pro is a desktop application for recording, viewing and analysing audio for acoustic engineering, product validation and production-line testing. Load or record a WAV file, pick a channel, and every chart, meter and analysis tool works on that signal.

![AAT Pro main window](https://aat-rr.github.io/AAT/guide/images/main_window.png)

## Download

| File | Choose it when |
|---|---|
| [`AAT_Pro_Setup_1.9.9.exe`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.9.9/AAT_Pro_Setup_1.9.9.exe) — Windows installer | You can install software on the PC (20.2 MB) |
| [`AAT_Pro_Portable_1.9.9.zip`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.9.9/AAT_Pro_Portable_1.9.9.zip) — Windows portable | The PC is locked down, or you want to run from a USB drive. Unzip and run (25.1 MB) |
| [`AAT_Pro_1.9.9_macOS26_arm64.dmg`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.9.9/AAT_Pro_1.9.9_macOS26_arm64.dmg) — Mac | Apple silicon (M1 or newer), macOS 26 or newer (43 MB) |
| [`AAT_Pro_1.9.9_macOS26_arm64_portable.zip`](https://github.com/AAT-RR/AAT/releases/download/AAT_Pro_v1.9.9/AAT_Pro_1.9.9_macOS26_arm64_portable.zip) — Mac portable | Same Mac, without moving the app into Applications. Run the included `First_Run.command` (38 MB) |

The two Windows files contain the same program; you only need one. Windows 10 or 11, 64-bit, no administrator rights needed. The Mac version is not signed with an Apple developer certificate, so the first start needs one extra step — see the [Mac first-start instructions](https://aat-rr.github.io/AAT/#mac-first-run).

Checksums (SHA-256) and step-by-step install instructions are on the [website](https://aat-rr.github.io/AAT/#install).

## What AAT Pro does

- **Load, record and play** WAV and FLAC files (MP3 and OGG for listening and viewing); multi-channel recordings (16 channels and more), dragged in as files or whole folders.
- **Analyse** with FFT, spectrogram, THD, Rub & Buzz, tonal noise (Tonal Teams), histogram, waveform statistics, channel crosstalk and more.
- **Compare channels and files** — Tonal Noise and Scan Test work on several channels or files at once, with PASS/FAIL tables.
- **Phase and delay** — Intel Channel Phase, Multichannel Check (delay, polarity, microphone position, channel matching, room RT60), and Locate Speaker.
- **Production checks** — Speech Test, Band Check, Scan Test and Stimulus Response Test, a golden reference for delay checks, and Audio Precision step tables (CSV).
- **Design simulators** — Isolation Chamber Sim and DOA Phase Budget Sim. These are estimates, not product data.
- **Reports** — save plots as images, data as CSV, and several results as one PDF.




---

## What's new in 1.9.9 (Windows and macOS)

- **Isolation Chamber Sim, Test distance:** optional **Mouth's clean limit** — the loudest level the mouth simulator reaches within its distortion limit. Distances that need more are marked red, and the page, CSV and report say how far the target level allows.
- **How to Use:** what the mouth's clean limit means and how to measure it; corrections.

---

## What's new in 1.9.8 (Windows and macOS)

- **Changed verdict:** a recording with no signal (silence, a dead or unplugged input) or with damaged samples is now **FAIL** in Tonal Teams, Tonal Noise and Band Check. Before, it passed.
- **Isolation Chamber Sim:** import the product's shape from an STL file (also the box and door), place microphones from a coordinate file, tip the product, a **Test distance** page, an estimate of the product's surface effect, **Export report (HTML)** and **Export 3D (STEP)**.
- **DOA Phase Budget Sim:** Export report (HTML).
- **Loaded Files:** Rename..., and double-click to play.
- **Distortion & Noise (THD+N):** a drop-out in a sweep, or a channel that cannot be measured, fails a limit; long recordings need much less memory.
- **DOA Analysis:** a source straight ahead is handled; coordinate files saved by Excel with semicolons or decimal commas are read.
- **Recording:** lost samples are reported; if the input device stops, what was recorded is kept.
- **Mac, when updating:** macOS asks for microphone access once more (the app has a new internal identifier). Settings and the license stay.
- **Fixes:** a damaged settings file no longer stops the program from starting; closing Convert Audio Format during a conversion no longer crashes; WAV files whose header claims too much are read at the correct level; a WAV that cannot be saved completely is reported; limit tables with `1,000` or three points import correctly; Split Multi-Channel asks before replacing files.

---

## What's new in 1.9.7 (Windows and macOS)

- **Distortion & Noise (THD+N), new tool:** THD+N, THD, harmonics, noise, SINAD and level of a steady tone, stepped sine, sweep or level ramp; no reference file needed. Limits with PASS / FAIL, comparison curves, CSV and PDF report.
- **Highlight and hide curves:** click a name in the legend or in the list beside a chart; right-click to show only it, hide it or show all.
- **Multichannel Check:** one function at a time from a list on the left; a picture of the microphone array shows which microphones are off and by how much; the coordinate CSV is remembered and can be deleted.
- **DOA Analysis:** several recordings compared, GCC-PHAT, choice of microphones and frequency bands, direction by band, confidence check, editing in the chart, sound wave animation and Save GIF.
- **DOA Phase Budget Sim:** array taken from DOA Analysis, product box and 3D view.
- **Plot FFT:** smoothing method, reference channel in the result window, remembered phase table frequency, Pop Out per channel, parameter sections that fold away.
- **Effects:** Normalize, Delay (per channel, sub-sample) and Channel Mixer; Adaptive Noise Cancellation with many channels.
- **Realtime Spectrum:** peaks and THD+N follow the shown range.
- **Tonal Teams:** Save CSV adds a Delta_dB column per channel.
- **AI Summary:** shows the sound direction for multichannel recordings.
- **Claude (AatCli):** new tools for Distortion & Noise and DOA Analysis.


---

## What's new in 1.9.6 (Windows and macOS)

- **Effects > Filter and EQ** (new): FFT Filter (draw any curve), Graphic Equalizer (10 Bands), Notch Filter (six points you drag in the graph), Parametric Equalizer and Scientific Filter. Each shows a live curve of the result and adds the result to Loaded Files or saves it as a WAV file.
- **Speaker Test SOP:** the SPL chart takes most of the window height; black colour scheme with readable text.
- **Verdict line** under Coupling Metrics: PASS or FAIL from THD and Dynamic PRB limits.
- **Test Steps box:** four or five steps for the Architecture you picked (Tweeter, Full Range or Woofer).

---

## What's new in 1.9.5 (Windows and macOS)

- **Effects menu** (new): **Invert Polarity** (flips the sign of the samples, to check the polarity of a mic or speaker chain) and **Reverse** (plays the samples backwards). Both work on the ticked channels and either add the result to Loaded Files or save it as a WAV file.
- **Analyze menu** (was Tools) has only the analysis items. Merge Mono WAVs, Split Multi-Channel WAV and Convert Audio Format moved to File; Refresh Audio Devices to Record & Play; Unit Converter to Design.
- **Design menu** grouped: microphone designs first, then speakers, chambers and the reference pages.
- **AAT logo** on the upper right of each large chart, 3D view and drawn diagram, and on the home page. Saved pictures do not carry it.
- **Mems Mic Design:** settings in six sections that open and close; one to four mics; a Reference mic selector at the graphs; the Teaching Figure tab is now Port Resonance; Reset view puts back the starting view; hover help throughout.
- The window title is now AAT Pro - Audio Analysis & Test Suite.

---

## What's new in 1.9.4 (Windows and macOS)

- **Crosstalk (new, Tools menu):** channel-to-channel leakage of a multi-channel recording in which the channels were driven one at a time, as a coloured matrix with a timeline, spectra, an optional limit and CSV export.
- **Realtime Spectrum:** calibration with a choice of calibrator (94 / 114 dB and your own) and a tone check; units dBFS, dB SPL and dBA; octave smoothing; the five highest peaks with labels; Pause; THD+N; an input-device list inside the window.
- **Home page:** one Check Mic button checks both microphones when Record 2 Mics is ticked.
- **Computer Information** opens the recordings, settings and log folders with one click. On the Mac, recordings are saved in Documents/AAT/recordings.

---
## What's new in 1.9.3 (Windows and macOS)

- **Connecting Claude is one step:** the installer has a tick box that does it; the portable version has Connect_to_Claude.bat to double-click. Uninstalling, or Disconnect_from_Claude.bat, removes only that copy's connection.

---

## What's new in 1.9.2 (Windows and macOS)

- **AI Summary (experimental):** a button on the home page reads the loaded files and says what each one is, what to look at and the figures per channel, with links that open the matching tool. A hint, not a PASS / FAIL result.
- **Good / Bad memory:** mark recordings Good or Bad in a category; later files of that category are compared with them.
- **Claude (AatCli):** Claude can now use the AI Summary and that memory, go through a whole folder, and run Sweep Analysis, Band Check and Tonal Noise.
- **Multichannel Check:** Skip start leaves out the click at the start of a recording.
- **Microphones:** two microphones are numbered, and there is a Check Mic 2 button.

## What's new in 1.9.1 (Windows and macOS)

- **Tools > Spectrogram:** a **Log frequency axis** checkbox (all panels at once; linear is the default), round-number
  time and frequency labels with tick marks, a mouse read-out of time, frequency and level for the cell under the cursor,
  and the threshold and black-and-white / colour choice can be changed in the window itself (no new analysis needed).

---

## What's new in 1.9.0 (Windows and macOS)

- **Tools > Mic Sensitivity:** the sensitivity of each microphone channel from a calibrator recording (94 or 114 dB SPL),
  with checks on the recording, a comparison with the data sheet and V/Pa. The result can be saved as a microphone
  calibration file (`*.miccal`) and loaded in the real-time level meter and Waveform Statistics.
- **Tools > Waveform Statistics:** one row per channel with the items across the top, a draggable split between table
  and chart, Pop Out for the chart, SNR at Ref SPL and the dBA change between 1 s pieces (microphone self-noise).
- **Tools > Sweep Analysis:**
  - **Perceptual Rub & Buzz (phon):** how loud the Rub & Buzz harmonics are to a listener, shown on the right axis
    when ticked, in the hover box and in the CSV. A hearing model of AAT Pro's own, not fitted to SoundCheck; read it as a trend.
  - **Mic sensitivity** box (default -39 dBFS) for Perceptual R&B.
  - **THD counts harmonics 2 and 3; Rub & Buzz counts 10 to 15** (as SoundCheck's harmonic list), up to 2.4 kHz at 48 kHz.
    The numbers differ from earlier versions.
  - The lead tone is skipped, 100 ms steps and the 100 Hz step are measured, and a noisy recording with a quiet start
    is analysed (noise about 14 dB or more under the sweep).
  - **Save CSV**, limit lines with PASS / FAIL, and a clearer chart with all values on hover.
- **Tools menu** grouped by purpose.

---

## What's new in 1.8.8 (Windows and macOS)

- **Tools > Intel Channel Phase** (inter-channel phase against a reference channel):
  - **Delay check and Summary:** the Summary table says when the measured delay is unclear (a second delay fits almost as well) and shows the lowest coherence of each curve; the delay can be measured in a band only.
  - **Repeatability:** with several files loaded, a table shows how much the phase and the delay differ between the runs.
  - **Settings window:** a **Reference channel** drop-down (it starts on the reference you chose last time), **Set the frequency spacing** (for example 10 Hz = 4800 points at 48 kHz), **Overlap** (0-95 %) and **Window** (Blackman, or 4-term Blackman-Harris as in SoundCheck), and **Hide frequencies with low coherence** with a threshold.
  - **Result window:** wrapped / unwrapped phase can be switched after the run; **Show: Phase / Coherence / SNR (dB)**; **Ch N only** draws one channel across all files; a legend list for runs with many curves.
  - **Octave bands:** the phase can be averaged in octave bands (1/3, 1/6, 1/12, 1/24 or 1/48 octave) between a start and an end frequency, to match SoundCheck's log resolution.
  - **Legend list:** with many curves (more than 8), the legend of the main charts, Plot FFT, Histogram and Waveform Statistics moves to a scrollable list on the right; the **Legend** button shows or hides it.
  - Faster: the channels are computed side by side on all CPU cores.

---

## What's new in 1.8.7

- **Tools > Noise Suppression**: reduces background noise in a recording (RNNoise, built in, no internet needed).
- **Plot FFT**: **Split into equal parts** (averaged STFT); **Keep this curve** (up to 10, kept for this session only); a colour button per curve; **Save Curves to CSV**.
- **Playback**: a larger output buffer against crackling and hiss on some sound cards; sound-card underflows are written to the log panel as &ldquo;ran out of data&rdquo;.

## What's new in 1.8.6

- **Isolation Chamber Sim, Wave tab**: scrolls on small screens, its text no longer lies over the picture, it has a colour bar with an explanation, and **Pop Out** opens the whole Wave tab in a window of its own.
- **Isolation Chamber Sim, table**: a table under the product (material, thickness, openings) with its reflection and resonance estimate.
- **Isolation Chamber Sim, measured curves**: **Import a measured curve** on the Field quality page (deviation) and on the Isolation page (isolation, including 1/3-octave report labels such as 1k25); an example is in <span class="mono">doc/examples/measured_isolation_sample.csv</span>. With **Wall unknown** the measured isolation replaces the model: the wall is locked and an equivalent wall is derived.
- **Isolation Chamber Sim, files**: a calibration file <span class="mono">chamber_calibration.ini</span> next to the saved settings; examples of your own wall structures; **Save / Load box file** keeps the whole box in one .ini file.
- **Play Next File Automatically**: in the **Record & Play** menu: loaded files play one after another.
- **Messages**: a tool that lacks what it needs says so in a message box, not only in the status bar.

## What's new in 1.8.5

- **Isolation Chamber Sim**: **Pop Out** opens the 3D box view in a window of its own, larger and still linked to the settings. A **Suggested minimum box size** for your product and the measuring distance can be taken into the box. A **Door**, whose opening follows the product size, is drawn in the 3D box and counted in the isolation. The Field quality page scrolls instead of laying text over the chart. The simulation remembers its settings between runs and can be reset to the start values.
- **Isolation Chamber Sim, Wave tab**: animates the field (standing wave and pulse with reflections), shows how much is reflected, has a reflections-only view, a frequency sweep, a row of microphones, sound paths with running pulses in the 3D box, a deviation map and **Save GIF**.
- **Recording**: **Record until I press Stop** (on by default); the Record button becomes **Stop** while recording.
- **Loaded Files**: right-click a file to **Play** it or to **Show in Folder**.
- **Playback**: Play and Loop sit above the waveform, a click on the waveform moves the red playhead there, and the new **Record & Play** menu has **Playback Speed** (0.25x to 2x).
- **Stereo files**: a stereo file opens on **All Channels** in the Channel box.
- **Menus**: the home-page buttons are also in the File and Edit menus.

## What's new in 1.8.4

- **Time as h:mm:ss**: the **Time** button beside the waveform switches its axis between seconds and hours:minutes:seconds.
- **Stereo views**: while two channels are heard left and right, the Bars and LED views show them side by side.
- **Memory**: playing one channel of a long recording takes half the memory it took in 1.8.3.
- **Windows open on one screen**: the program starts maximized, fits a laptop screen, and tool windows no longer open across two screens.
- **Help > Computer Information** (new): system, processor, memory and screens of this computer.
- **3D Waterfall**: draws the whole file to begin with (also in Export Report), shows how long it is and has a **Whole File** button. Long computations show a progress bar with the time left and **Cancel**, and need much less memory.
- **macOS** moves from 1.7.1 to 1.8.4 and includes all the changes listed here.

## What's new in 1.8.3

- **On the Mac**: M4A, AIFF and CAF files load too; AAC and other lossy codings are treated like MP3.
- **Stereo playback**: with **All Channels** and two channels ticked, the first plays on the left speaker and the second on the right. The line at the bottom right says whether two-channel audio is really stereo.
- **Fixes and details**: long file names scroll above the charts instead of widening the window; WAV files in the extensible format are read.

## What's new in 1.8.2

- **Long recordings**: a large file is asked about before it is loaded (all of it or a part), loading and analysis can be cancelled, and the program can be closed during an analysis.
- **Much less memory**: a loaded file takes about the size of its samples once. A 30 minute stereo MP3 needed 2.6 GB at its peak and now needs 0.7 GB.
- **Save Image**: available on the popped-out chart and on the analysis windows. Saved pictures carry the faint AAT emblem in the upper right corner.

## What's new in 1.8.1

- **Tools > Speech Test** (new): STOI, speech level, noise, SNR and frequency response of recordings against the speech file that was played, or comparisons between recordings without one.
- **Chart axis ranges**: double-click an axis to type its range; it is remembered, and **Auto** brings back the full range.
- **While playing**: live spectrum, bar and LED views in octave-fraction bands with peak hold, **A/B listening** between two loaded files, and switching the channel.
- **Convert Audio Format**: starts with the loaded files.

## What's new in 1.8.0

- **FLAC, MP3 and OGG Vorbis**: these files load beside WAV. MP3 and OGG are lossy: they play and show on the charts, and the tools that judge or measure do not run on them.
- **Tools > Convert Audio Format** (new): to WAV or MP3, several files at once.
- **Pop Out**: draws one chart per channel when several channels are shown, with a common scale and linked zoom.
- **Smaller packages**: the video tours are no longer inside them; the user guide links to them on this website.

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

AAT Pro uses the Qt libraries under the GNU Lesser General Public License, version 3: Qt 6.11.1 in the Windows version (from 1.7.0) and Qt 6.12.0 in the Mac version (from 1.7.1). MP3 files are written with LAME 4.0 (Windows from 1.8.0, Mac from 1.8.4), and the Mac packages also carry mpg123 1.34.1, both under the GNU Library / Lesser General Public License. Details, including how to replace the libraries and where to get their source code, are in the [Open-source software section of the website](https://aat-rr.github.io/AAT/#open-source), the [Windows third-party notices](https://aat-rr.github.io/AAT/guide/third_party_notices.html) and the [Mac third-party notices](https://aat-rr.github.io/AAT/guide/third_party_notices_mac.html).

Source code: [LAME 4.0](https://downloads.sourceforge.net/project/lame/lame/4.0/lame-4.0.tar.gz), [mpg123 1.34.1](https://www.mpg123.de/download/mpg123-1.34.1.tar.bz2). From 1.8.7, Noise Suppression uses RNNoise (BSD 3-clause license; source: [rnnoise v0.2](https://github.com/xiph/rnnoise/releases/tag/v0.2)). Qt source code: [qtbase 6.11.1](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtbase-everywhere-src-6.11.1.tar.xz), [qtsvg 6.11.1](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtsvg-everywhere-src-6.11.1.tar.xz), [qtimageformats 6.11.1](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtimageformats-everywhere-src-6.11.1.tar.xz), [qtbase 6.12.0](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qtbase-everywhere-src-6.12.0.tar.xz), [qtsvg 6.12.0](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qtsvg-everywhere-src-6.12.0.tar.xz)

## Classic AAT (older version)

The original Audio Analysis Tool (Windows 32-bit, and the older Intel Mac build) is kept for reference. It is no longer developed; use AAT Pro for new work.

- Download: [`AAT.exe`](https://github.com/AAT-RR/AAT/releases/download/Window_OS/AAT.exe) (Windows, latest classic build)
- Samples: [Python sample code](https://github.com/AAT-RR/AAT/releases/download/Window_OS/sample_code_tonal_noise.py) · [sample WAV](https://github.com/AAT-RR/AAT/releases/download/Window_OS/5k_tonal.wav)
- Full description, command-line usage and `aat.ini` settings: [classic AAT page](https://aat-rr.github.io/AAT/classic.html)

3 year key: github-2Tl-2jt-68765384dbbd5f36, expired date: 11/2/2028
