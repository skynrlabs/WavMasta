# <img src="docs/icon-128.png" alt="" width="48" align="center"> Skynr Master

*Formerly **WavMasta**. Same app, new name: your settings, presets and projects carry over.*

[![License](https://img.shields.io/badge/license-Skynr_Master_License-blue?style=flat-square)](LICENSE)
[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-%2412.99-0078D6?style=flat-square&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NBM4FQGLK8V)
[![skynrlabs.com](https://img.shields.io/badge/skynrlabs.com-%2412.99-8B5CF6?style=flat-square)](https://skynrlabs.com/master/)
[![Free demo](https://img.shields.io/badge/free_demo-Windows_%7C_Mac_%7C_Linux-2EA44F?style=flat-square)](https://skynrlabs.com/master/)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6?style=flat-square)

> Clean up and master your songs, ready for release.  
> Hiss, hum and harsh highs out. Streaming-ready loudness in.

<p>
  <a href="https://apps.microsoft.com/detail/9NBM4FQGLK8V"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>
</p>

$12.99 on the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V): signed by Microsoft, installs in one click and updates itself. Prefer a regular installer, or on a Mac? Get it from [skynrlabs.com](https://skynrlabs.com/master/) for the same $12.99 (Windows, Mac and Linux). Want both apps? [Skynr Master and Skynr MIDI together](https://itch.io/s/224163/skynr-labs-audio-toolkit-bundle-skynr-midi-skynr-master) are $17.99.

🎧 **Try it free first.** The free demo is on [skynrlabs.com](https://skynrlabs.com/master/) for Windows, Mac and Linux, and as the free trial on the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V). Check, every cleanup and mastering setting and Before/After work in full. Saved masters have a soft chime in them, it masters up to 3 songs at a time, and reference matching and album mode are in the full version.

![Skynr Master screenshot](docs/screenshot.png)

**More:** [skynrlabs.com/master](https://skynrlabs.com/master/) &nbsp;·&nbsp; [Blog](https://skynrlabs.com/blog/) &nbsp;·&nbsp; [Support and FAQ](https://skynrlabs.com/support/) &nbsp;·&nbsp; [Contact](https://skynrlabs.com/contact/?app=master)

---

## What Is Skynr Master?

Skynr Master is a desktop tool that takes your finished mix and makes it release-ready. It checks the song for problems (steady hiss, mains hum, a whine, fizzy top end, sharp "s" sounds, bass spread too wide), cleans them up, gives it a gentle tone shape and glue, and brings it to the right loudness for Spotify, Apple Music and YouTube with peaks kept safely under the ceiling.

Press **Before** and **After** on any song to hear the difference at equal loudness, then **Master** to save `<song> - master.wav` next to the original. Your original is never changed.

---

## 💬 Why Skynr Master?

Getting a mix to sound finished usually means a chain of plugins, a loudness meter and a lot of guessing. Online mastering services work, but they cost money per song and you can't see what they did.

Skynr Master does the standard mastering steps in one window, tells you in plain English what it found and what it changed, and lets you hear the result fairly before you save anything.

---

## ✨ Features

- 🔍 **Check this song**: measures loudness and true peak, and finds hiss, hum, whine, harsh highs, sharp "s" sounds, wide bass, parts that cancel in mono and clipping, with a suggested fix for each. It knows hi-hats from hiss and a held pad from a whine, so it only suggests fixes your song needs
- 🧹 **Noise reduction**: a gentle de-hisser that works where hiss lives (above 1 kHz) and never touches the bass or the body of the mix
- 🔌 **Hum and whine removal**: finds tones that sit there the whole song (50/60 Hz hum, a whine, ringing) and notches them out with very narrow filters, while the notes in your music are left alone
- ✨ **Tame harsh highs**: softens fizzy, brittle top end, common in AI-generated songs; **Check** works out how many dB your song needs
- 🐍 **De-esser**: turns down sharp "s" and "t" sounds in the vocal, only while each one lasts and only above 4.5 kHz; **Check** suggests an amount when it hears them
- ✂️ **Trim and fade**: cuts dead air off both ends (without clicks) and fades the ending smoothly; **Check** spots songs that stop suddenly
- 🔈 **Keep bass centred**: folds the bass below 120 Hz to mono so it holds up on phones and small speakers; **Check** suggests it when the bass is spread wide, and warns when parts of a song cancel out in mono
- 🎚️ **Tone presets**: Neutral, Country, Roots rock, Pop, Warm, Bright, all gentle (within 2 dB)
- 🎯 **Match a reference**: pick a released song you love and Skynr Master matches its tonal balance, density, stereo width and loudness, as closely as you choose, and History shows exactly what it changed
- 🧲 **Glue and width**: bus compression to hold the mix together (Smooth, Punchy, or Three-band so a loud kick doesn't duck the vocal), and stereo width that keeps bass and kick centred
- 📏 **Loudness targets**: Streaming (-14 LUFS), Apple Music (-16), YouTube (-14), Podcast (-16), Loud (-11), Very loud (-9), with a look-ahead true-peak limiter that never clips
- 🔊 **Soft clip**: on loud masters, the sharpest peaks are rounded off smoothly before the limiter, so the mix doesn't pump and still lands on target (Auto, Always or Off in Settings)
- ▶️ **Fair before/after**: hear the loudest 20 seconds, or tick **Whole song**, of the original and the master at the same loudness. Switch between them mid-song and the music carries on from the same spot; change a setting while it plays and you hear the new master from the same spot too
- 🔁 **Loop A–B**: drag the A and B markers on the waveform to loop the part you're working on
- 〰️ **Waveform before and after**: the master drawn over the original, with the ceiling and the stretch you heard, so you can see what changed
- 💾 **Formats**: WAV 24-bit (for distributors), WAV 16-bit with dither (CD), FLAC, MP3 320, and AAC or Apple Lossless (.m4a) when ffmpeg is installed. Save at 44.1 or 48 kHz (still exactly on your loudness target), and the song's title, artist and cover art come along
- 🎛️ **Your own sounds**: save a song's settings under a name ("My vocal sound") and use them on any song; **Suno song** is a ready-made one-click sound with the cleanup AI-generated songs usually need
- 📦 **Batch and albums**: drop a whole folder; **Apply to all songs** copies one sound to the rest
- 💿 **Album mode**: listens to the whole set, matches the songs' tone to the album's average and masters them all to the same loudness, so the record plays as one
- 📋 **A report for every master**: History shows each song's clipping, true peak, loudness, punch, loudness range, stereo correlation (mono-safe or not), what cleanup removed (hiss, hum and whine, harsh highs, sharp "s" sounds), what was trimmed and how it ends
- ✅ **Always know where you stand**: each song shows when it's saved, and says *changed · master again* if you tweak it afterwards
- 🗂️ **Projects**: save the whole session (songs, sounds, loop markers) as a `.skynrmaster` project and pick it up later (older `.wavmasta` projects still open)
- 🧭 **Everything on one page**: History, Settings and Help open as panels beside it, with keyboard shortcuts

---

## 📸 Screenshots

<table>
<tr><td width="50%"><img src="docs/shot-reference.png" alt="Match a reference song"><br><sub>Match a reference song</sub></td><td width="50%"><img src="docs/shot-loop.png" alt="Loop A–B and fair Before/After"><br><sub>Loop A–B and fair Before/After</sub></td></tr>
<tr><td width="50%"><img src="docs/shot-release.png" alt="Prepare Release for your distributor"><br><sub>Prepare Release for your distributor</sub></td><td width="50%"><img src="docs/shot-history.png" alt="A report for every master"><br><sub>A report for every master</sub></td></tr>
</table>

---

## 📥 Install

### Windows: Microsoft Store (recommended)

1. Open **[Skynr Master on the Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V)** and buy it ($12.99 USD, or the local price where you are).
2. Open **Skynr Master** from the Start menu.

The Store version is signed by Microsoft, so there's no security warning, and it **updates itself** automatically. Every update is free. To remove it, use **Settings → Apps → Skynr Master → Uninstall**.

### Windows: installer from skynrlabs.com

1. Download **`Skynr Master_x.y.z_x64-setup.exe`** from [skynrlabs.com](https://skynrlabs.com/master/) ($12.99 USD; payment and downloads are handled by itch.io).
2. Run it and click through the installer. No admin rights needed.
3. Open **Skynr Master** from the Start menu (or the desktop shortcut, if you ticked it).

> Windows may show **"Windows protected your PC"** because this installer isn't code-signed. Click **More info → Run anyway**, or get the signed version from the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V).

To update, run the newer installer. To remove, use **Settings → Apps → Skynr Master → Uninstall**. Use one version or the other, not both.

### Mac: app from skynrlabs.com

1. Download the Mac disk image (`.dmg`) from [skynrlabs.com](https://skynrlabs.com/master/). One download works on both Apple Silicon and Intel Macs.
2. Open it and drag **Skynr Master** into your **Applications** folder.
3. Open **Skynr Master** from Applications.

The Mac app is signed and notarized by Apple, so it opens without a security warning. It needs macOS 11 (Big Sur) or newer. To update, replace the old Skynr Master in Applications with the new one; your settings are kept.

### Linux

Download the `.deb` (Ubuntu, Debian, Mint and the like) or the `.AppImage` (any distribution) from [skynrlabs.com](https://skynrlabs.com/master/). Install the `.deb` with your software installer or `sudo apt install ./skynr-master_*.deb`; or make the AppImage executable (`chmod +x Skynr*Master*.AppImage`) and run it.

---

## ⚙️ How It Works

Everything happens on the **Master** page, top to bottom:

1. **Drop your songs** (or a whole folder) onto the window, or click **Add songs...** (WAV, FLAC, MP3, AIFF or OGG). Use your final mix, ideally peaking around -3 to -6 dB with no limiter on the master bus.
2. **Click a song**, then **Check this song**. Skynr Master lists what it found; **Use suggestions** sets the cleanup for you.
3. Pick a **Tone** and **Loudness** (or choose a **Reference** song to match, and how closely with **Match**), how much **Glue** and its style (**Smooth**, **Punchy** or **Three-band**), and a **Fade-out** if the song stops suddenly. **Apply to all songs** copies the sound to the rest; tick **Album mode** to also match their tone and loudness as a set.
4. Press **After** to hear the master and **Before** to hear the original, both from the loudest part of the song at the same loudness. The song you're hearing says *▶ playing after* in the list, and the button turns into **Stop** while it plays. Change a setting while it plays and Skynr Master masters again in the background and carries on from the same spot with the new sound; the waveform card shows *Updating…*, then *Updated*. The waveform draws the master over the original. While a song plays, the songs list stays put so the settings on screen always match what you hear; press **Stop** to pick another song.
5. Click **Master** (it says how many songs). Each row shows when its file is saved, and says **changed · master again** if you change a setting afterwards.

### Playback and projects

On wider windows, Songs and mastering settings sit side by side. Narrower windows stack them.

Click the waveform to seek, or drag **A** and **B** to set the range for **Loop A–B** (the playhead stays inside the loop).
Switch **Before** and **After** during playback to compare the same position with a short crossfade.
**Match loudness**, **Mono** and **Volume** affect monitoring. Pick the output next to the volume slider.

Use **Project** to create, open or save a `.skynrmaster` session (older `.wavmasta` projects still open). Projects store per-song sound settings, references,
album mode, loop markers, monitoring controls and export preferences. Audio stays in separate files. Move the
project with its audio to preserve relative links, or choose **Project → Relink missing audio** to point to
moved sources and references. **Open Recent** lists recently used projects. **Ctrl+O** continues to add audio.

### Prepare a release

Choose **Prepare Release** beside **Master** to export one package containing the selected formats and extras.
Each song gets its own folder with its masters, optional JPEG or PNG cover, metadata JSON and mastering report.
Metadata uses the source tags and accepts overrides in the export dialog. Promotional WAVs use the loudest
available 15, 30, 45 or 60 seconds of the master. MP3 delivery uses 44.1 kHz when the chosen rate cannot
encode at 320 kbps. A new numbered package folder keeps earlier exports intact. The demo's song limit and
audible watermark apply to release audio, including the excerpts.

**History** lists everything Check, Before/After and Master did. Under each mastered song is a short report: clipping, true peak, loudness, punch, whether the peaks were soft-clipped, what cleanup removed, trimming, the ending, the bass, and the tone and glue used. A song matched to a reference shows what the match changed: the EQ moves, the glue and width it chose, and how much the level moves compared with the reference. An album master adds how closely the songs' loudness now matches. Double-click a saved song to open its folder.

Click the save destination in the bottom bar to choose a folder for **Master**. Select **Use song folders** to save next to each source again. **Prepare Release** lets you choose a destination for each package.

**Settings** holds the master format, sample rate, peak ceiling, soft clipping and other export defaults.

### The chain

| Step | What it does |
|---|---|
| Trim | Cuts silence off both ends, keeping a short breath before the first note |
| Rumble filter | Removes sub-bass below 25 Hz you can't hear but that eats loudness |
| Hum and whine | Very narrow notches on steady tones (found on the untouched audio first) |
| Noise reduction | De-hisses above 1 kHz, only what sits near the noise floor |
| Tame harsh highs | A gentle shelf cut above 11 kHz |
| De-ess | Turns the band above 4.5 kHz down only while an "s" lasts |
| Album match | Nudges the song's tone toward the album's average (album mode only) |
| Tone or reference | A gentle EQ shape, or a linear-phase match to your reference song's tonal balance; with a reference, Glue and Stereo width are also set to match its density and width |
| Keep bass centred | Mono below 120 Hz (when turned on); everything above keeps its width |
| Stereo width | Mid/side width; bass and kick stay centred |
| Glue | Bus compression: Smooth, Punchy (slower attack) or Three-band (bass, mids and highs each on their own) |
| Fade-out | Smooth fade to silence (before loudness, so the song still lands on target) |
| Loudness and limiter | Lands on the target LUFS with a look-ahead true-peak limiter; never clips. For masters louder than -14 LUFS an oversampled soft clipper rounds off the sharpest peaks first, so the limiter pumps less (Settings: Auto, Always or Off) |

### ⌨️ Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl+O` | Add songs |
| `Ctrl+I` | Check the selected song |
| `Space` | Play, or switch between Before and After |
| `Ctrl+B` / `Ctrl+P` | Hear before / after |
| `↑` `↓` | Pick a song |
| `Esc` | Close the open panel, or stop playback |
| `Ctrl+Enter` | Master |
| `Ctrl+N` / `Ctrl+S` / `Ctrl+Shift+S` | New project / save / save as |
| `Ctrl+2` to `Ctrl+4` | History, Settings, Help (again to close) |
| `F1` | Help |
| `Ctrl+Q` | Quit |

---

## 💡 Tips

- Mastering polishes a good mix; it can't fix a bad one. If the vocal is buried or the bass is boomy, fix it in the mix first.
- Louder isn't better on streaming. Spotify and YouTube turn songs down to about -14 LUFS, so a -9 master just ends up sounding flatter. If you do want it loud, leave **Soft clip** on Auto so it keeps its punch.
- Pick the glue style by ear: **Punchy** for songs built on live drums, **Three-band** when a big kick or bass makes the vocal dip, **Smooth** for everything else.
- Go easy on noise reduction. 30-50% is usually enough; above about 70% it can sound watery. Always check with **After**.
- Clipping in your mix can't be undone. If **Check** reports clipping, export the mix a few dB quieter.
- Pick a reference in the same style as your song, mastered the way you want yours to sound. Start at the default **Match** of 80% and adjust by ear.
- Upload **WAV 24-bit** to your distributor (DistroKid, CD Baby, TuneCore and others).

---

## 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| **"Windows protected your PC"** when installing | That's the installer from skynrlabs.com, which isn't code-signed. Click **More info → Run anyway**, or install the signed version from the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V). |
| The Mac app won't open | Make sure you dragged it into **Applications** first and are on macOS 11 or newer. If it still won't start, [open an issue](https://github.com/skynrlabs/SkynrMaster/issues) and say which Mac and macOS version you have. |
| The master sounds squashed or lifeless | Use **Streaming (-14 LUFS)** instead of Loud or Very loud, lower **Glue** to 20-30%, or try the **Punchy** glue style. |
| The vocal dips every time the kick or bass hits | Set the glue style to **Three-band**. |
| Matching a reference barely changes anything | Raise **Match** towards 100%, and check **History**: the Reference rows show what it changed. If the reference is in a different style from your song, try one closer to it. |
| Matching a reference goes too far | Lower **Match**. 60-80% keeps more of your own mix's character. |
| Watery, swirly or "underwater" sound | Lower **Noise reduction**. 30-50% is usually plenty. |
| The highs sound dull | Lower **Tame harsh highs** and **Noise reduction**, or try the **Bright** tone. |
| Vocals sound lispy or dull after de-essing | Lower **De-ess**. 30-50% is usually enough. |
| Album songs still sound different | Album mode matches overall tone and loudness, not arrangement. Check that one song isn't using a **Reference**: a reference decides that song's tone, density and width instead. |
| **Check** says parts of the song cancel out in mono | A track in the mix is out of phase (often a stereo widener or a flipped mic). Mastering can't fix it; check the mix, or try the song on a phone speaker to hear it. |
| A hum or buzz is still there | Hum removal only catches tones that stay steady the whole song. A buzz that comes and goes, or changes pitch, needs fixing in the mix. |
| **Check** reports clipping | The mix itself is clipped and mastering can't undo it. Export the mix a few dB quieter and master that. |
| Crackles or distortion after uploading | Set **Peak ceiling** to -2.0 on the **Settings** page and master again. |
| My song sounds quieter than others on Spotify | That's normalisation: Spotify plays everything at about the same loudness. A -14 LUFS master loses nothing. |
| No sound when pressing Before or After | Check the output picked next to the volume slider, your system volume and that headphones or speakers are connected. Pick **System default** if the device you chose was unplugged. |

Still stuck? [Open an issue](https://github.com/skynrlabs/SkynrMaster/issues) with your settings and, if you can share it, a short clip of the song.

---

## 🔐 Privacy

Skynr Master runs entirely on your computer. Your audio is never uploaded anywhere. Projects and release packages are written to the locations you choose. A small `settings.json` remembers export defaults, saved sounds and recent projects, plus the window's size and position. It is stored in `%APPDATA%\Skynr Master` on Windows, `~/Library/Application Support/Skynr Master` on macOS or `~/.config/skynr-master` on Linux. Before/After plays straight from memory; nothing is written to disk until you master.

---

## 💜 Support Skynr Master

Skynr Master is made by one person. If it saves you time, you can buy it for $12.99 on the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V) or at [skynrlabs.com](https://skynrlabs.com/master/) (both apps together are $17.99 with the [bundle](https://itch.io/s/224163/skynr-labs-audio-toolkit-bundle-skynr-midi-skynr-master)), or sponsor Skynr Labs on [GitHub Sponsors](https://github.com/sponsors/skynrlabs). It keeps new features coming. A rating or review on the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V), starring the repo, and sharing it with other musicians all help too.

---

## 🐞 Bugs and ideas

Found a bug, a sound problem, or have an idea? [Open an issue](https://github.com/skynrlabs/SkynrMaster/issues/new/choose), or use the [contact form](https://skynrlabs.com/contact/?app=master&kind=bug) on skynrlabs.com. This repo is where Skynr Master is released and supported; the source code itself is private.

## 🔒 Security

See [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## 💬 Help

Questions about using it? See [Support and FAQ](https://skynrlabs.com/support/), send a message with the [contact form](https://skynrlabs.com/contact/?app=master), or email [support@skynrlabs.com](mailto:support@skynrlabs.com).

## 📄 License

Skynr Master is proprietary software under the [Skynr Master License](LICENSE). Copyright © 2026 Skynr Labs.

- **You can** install and use Skynr Master on computers you own or control, whatever you paid for it.
- **Your music is yours.** Masters you make with Skynr Master are yours to use however you like, commercial releases included.
- **You can't** share, sell or reverse-engineer Skynr Master without written permission (except as the third-party libraries' own licenses allow). Point people to [skynrlabs.com](https://skynrlabs.com/master/) or the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V) instead.

Earlier versions released under the MIT License, and the source code once published under the earlier source-available WavMasta License, stay under those licenses. See [LICENSE](LICENSE) for the full terms.

### Third-party libraries

Skynr Master is built on [Tauri](https://tauri.app) and [Svelte](https://svelte.dev) (MIT/Apache-2.0, MIT), [Symphonia](https://github.com/pdeljanov/Symphonia) (MPL-2.0), [RustFFT and RealFFT](https://github.com/ejmahler/RustFFT) (MIT/Apache-2.0), [cpal](https://github.com/RustAudio/cpal) (Apache-2.0), [hound](https://github.com/ruuda/hound) (Apache-2.0), [flacenc](https://github.com/yotarok/flacenc-rs) (Apache-2.0), [Lofty](https://github.com/Serial-ATA/lofty-rs) (MIT/Apache-2.0) and [Rayon](https://github.com/rayon-rs/rayon) (MIT/Apache-2.0); MP3s are written with [LAME](https://lame.sourceforge.io) (LGPL). The interface uses the [Roboto](https://fonts.google.com/specimen/Roboto) font (Apache-2.0).

---

Made by [Skynr Labs](https://skynrlabs.com) &nbsp;·&nbsp; [skynrlabs.com](https://skynrlabs.com/master/) &nbsp;·&nbsp; [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V) &nbsp;·&nbsp; [GitHub Sponsors](https://github.com/sponsors/skynrlabs)
