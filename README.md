<div align="center">

<img src="assets/social-preview.png" alt="VoiceX: free live voice changer for Windows, Mac and Linux" width="100%">

# VoiceX: free real-time voice changer for Windows, Mac and Linux

**Change your voice live in Discord, games, Zoom and Google Meet.** It has realistic AI voices,
14 fun effect voices and a 700+ meme soundboard, and it's free, with no ads and no watermark.

[![Download](https://img.shields.io/github/v/release/neevdhameliya7194-art/voicex?label=Download&style=for-the-badge&color=ff2e88)](https://github.com/neevdhameliya7194-art/voicex/releases/latest)
[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=for-the-badge&logo=windows)](#requirements)
[![macOS](https://img.shields.io/badge/macOS-12%2B-555555?style=for-the-badge&logo=apple)](#mac)
[![Linux](https://img.shields.io/badge/Linux-AppImage-f5a623?style=for-the-badge&logo=linux&logoColor=white)](#linux)
[![Downloads](https://img.shields.io/github/downloads/neevdhameliya7194-art/voicex/total?style=for-the-badge&color=7a2bff)](https://github.com/neevdhameliya7194-art/voicex/releases)

</div>

<p align="center"><img src="assets/demo.gif" alt="VoiceX in action: voices react to your voice, pages slide in" width="90%"></p>

## Who it's for
- **Gamers and Discord users** who want to sound like a robot, demon or chipmunk, or play memes into voice chat
- **Streamers and content creators** who want a character voice live, with no editing afterwards
- **Anyone on calls** (Zoom, Meet, Teams) who wants to have fun or keep their real voice private

## Install (one command)
Open **PowerShell** and paste:
```powershell
$f="$env:TEMP\VoiceX-Setup.exe"; iwr ((irm https://api.github.com/repos/neevdhameliya7194-art/voicex/releases/latest).assets | ? name -like 'VoiceX-Setup*').browser_download_url -OutFile $f; & $f
```
Or download **`VoiceX-Setup-<version>.exe`** from [**Releases**](https://github.com/neevdhameliya7194-art/voicex/releases/latest) and double-click it.
You don't need admin rights. The installer checks your PC and suggests:

| Version | Includes | Best for |
|---|---|---|
| **Full** | everything, plus realistic AI voices (about 4 GB downloaded during setup) | PCs with an NVIDIA graphics card |
| **Lite** | all effect voices, soundboard, type-to-talk and recording | any other Windows PC |

### Mac
Download from [**Releases**](https://github.com/neevdhameliya7194-art/voicex/releases/latest) (macOS 12 or newer), open it and drag **VoiceX** into **Applications**:
- **`VoiceX-<version>-arm64.dmg`** for Macs with Apple M1, M2, M3, M4 or newer
- **`VoiceX-<version>-x86_64.dmg`** for Intel Macs
- **First open:** VoiceX isn't signed with a paid Apple certificate, so macOS stops it once. Click **Done**, then go to System Settings → Privacy & Security, scroll down and click **Open Anyway**. You only do this once.
- **Virtual mic:** VB-CABLE for Mac (free, by VB-Audio) is included. In VoiceX click **Install VB-CABLE**, follow its installer and restart your Mac once. Then pick **VB-Cable** as your microphone in Discord or Zoom. BlackHole works too.
- **Hotkeys** need System Settings → Privacy & Security → **Accessibility** → VoiceX turned on.
- **AI voices on Apple Silicon** (M1 or newer, macOS 14+): they run on your Mac's own graphics chip, no NVIDIA card needed. Click an AI voice and VoiceX offers a free one-time download (about 1.1 GB). Macs start in **Gaming** quality, which keeps up on the Apple graphics chip. Intel Macs get everything except AI voices.

### Linux
Download **`VoiceX-<version>-x86_64.AppImage`** from [**Releases**](https://github.com/neevdhameliya7194-art/voicex/releases/latest), then:
```bash
chmod +x VoiceX-*-x86_64.AppImage && ./VoiceX-*-x86_64.AppImage
```
(Or right-click the file → Properties → *Allow executing as program*, then double-click it.)
- **No VB-CABLE needed.** VoiceX makes its own **VoiceX Virtual Mic** through PipeWire / PulseAudio. In Discord, choose it as your microphone.
- Type-to-talk uses espeak-ng: `sudo apt install espeak-ng` (or your distro's package).
- Hotkeys work in X11 and XWayland apps. AI voices aren't on Linux yet. Effect voices, rooms, soundboard, type-to-talk and recording all work.
- VoiceX updates itself on Linux too.

## Use it in 30 seconds
1. Run the installer and keep **Install VB-CABLE** ticked. It's the free virtual mic that lets other apps hear VoiceX, and it's included, so there's nothing extra to download. Windows asks for permission once.
2. Open VoiceX, pick your microphone and click a voice, for example **Demon**.
3. In Discord (or your game or Zoom), set your microphone to **CABLE Output**.
4. Talk. Friends hear the new voice. Press **Ctrl+Alt+V** at any time to switch back to your real voice.

> Tip: click **Hear myself** (wear headphones) to hear what others hear.

## Features
| | |
|---|---|
| 🎭 **Voices** | Realistic AI voices (RVC) plus Robot, Demon, Chipmunk, Alien, Ghost, Radio, Telephone, Giant and more |
| 🎶 **Auto-Tune** | Sing and every note snaps perfectly in tune, like pop and rap hits. **Studio Singer** keeps it gentle and natural |
| 🏟️ **Rooms** | Put any voice, AI voices too, in a bathroom, concert hall, stadium or cave, behind a wall, on a phone call, on the radio or on a walkie-talkie |
| 📺 **Stream tools** | Show your current voice on stream (OBS Browser Source), a control panel for OBS docks, and links for Stream Deck buttons. Only your own computer can use them |
| 🔊 **Soundboard** | 700+ meme sounds, or add your own. Star your favourites to keep them at the top, give any sound a hotkey, and it plays even while you're muted |
| 💬 **Type to talk** | Type a sentence and VoiceX speaks it into the call, in your current voice |
| 🎙️ **Studio** | Record yourself, change the voice of an audio file, or **train your own AI voice** |
| ⚡ **Smart** | Push-to-talk, profiles, a different voice for each app, and an on-screen overlay for games |
| ⌨️ **Hotkeys** | Work inside games: Ctrl+Alt+0–9 switch voices, Ctrl+Alt+X mutes, Ctrl+Alt+V turns the changer on or off |
| 🧹 **Mic cleanup** | Removes background noise (RNNoise) before changing your voice |
| 🔄 **Auto updates** | VoiceX tells you when a new version is out and installs it in one click |

<p align="center">
  <img src="assets/voices.png" width="49%" alt="Voices page">
  <img src="assets/sounds.png" width="49%" alt="Soundboard page">
</p>

## Requirements
- Windows 10 or 11 (64-bit), **macOS 12+** (Apple Silicon or Intel), or **Linux** (64-bit, with PipeWire or PulseAudio: Ubuntu 22.04+, Fedora, Mint, Debian 12, Arch…)
- Headphones (recommended, so your speakers don't feed back into the mic)
- **For AI voices:** an NVIDIA graphics card on Windows, or an Apple Silicon Mac (M1 or newer, macOS 14+). The effect voices and everything else work on any computer.

## Privacy
- **Your voice never leaves your PC.** All voice changing happens on your computer.
- VoiceX asks you to sign in (Google or email) the first time. It stores your email and the short profile
  you fill in. It doesn't record or upload what you say.
- VoiceX goes online only to sign in, to check for updates, and to download the AI voices during setup.

## FAQ
**Is it really free?** Yes. It has no trial, no ads and no watermark.

**Do I need to download VB-CABLE separately?** No. The VoiceX installer includes VB-CABLE by VB-Audio and installs it for you. If you skipped it, use Settings → **Install VB-CABLE**. If "CABLE Output" doesn't show up, restart your PC once.

**Discord can't hear the changed voice.** In Discord, go to Settings → Voice & Video → Input Device → **CABLE Output (VB-Audio Virtual Cable)**.

**How do I show my voice on stream?** Smart → **Stream tools** → turn it on and copy the *On-stream label* link. In OBS: Sources → ＋ → Browser → paste it. For a Stream Deck, right-click a voice or sound in VoiceX → **Copy stream link**, then use a *Website* action with *GET request in background* ticked.

**Is the AI voice delayed?** A little (a fraction of a second), depending on your graphics card. The effect voices are instant.

**Linux: Discord doesn't list VoiceX Virtual Mic.** Open VoiceX first (it creates the mic), then reopen Discord's voice settings.

**Windows SmartScreen warns me.** New apps without a paid signing certificate show this. Click *More info* → *Run anyway*.

## Feedback
Found a bug or want a voice or sound added? [Open an issue](https://github.com/neevdhameliya7194-art/voicex/issues/new/choose).
See [CONTRIBUTING.md](CONTRIBUTING.md) and the [CHANGELOG](CHANGELOG.md).

If VoiceX made you laugh, please **⭐ star this repo**. It helps other people find it.

## Credits
VB-CABLE by VB-Audio, [www.vb-cable.com](https://vb-cable.com) (included as is; VB-CABLE is a donationware, all participations are welcome) · AI voices: [Applio](https://github.com/IAHispano/Applio) / RVC (MIT) ·
Mic cleanup: RNNoise · Built with Python, PySide6 (Qt) and PyTorch. Full credits are installed with the app (`CREDITS.txt`).
Please don't use any voice to pretend to be a real person.

## License
VoiceX is free to use. See [LICENSE](LICENSE).
