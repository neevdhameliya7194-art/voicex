# Changelog

All notable changes to VoiceX. Newest first.

## [0.1.4] - 2026-12-18
### Added
- **Favourite sounds**: hover over any sound and click its ☆ to star it. Starred sounds get their own **★ Favourites** row at the top of the soundboard (also in the right-click menu), and they come first in the stream control panel.

## [0.1.3] - 2026-12-09
### Added
- **Auto-Tune** voice: sing and every note snaps onto a perfect note, like pop and rap hits. **Studio Singer** gently keeps singing in tune, with a soft double and a studio echo. Both are in the new **Music** filter.
- **Rooms** for every voice, AI voices too: bathroom, concert hall, stadium, cave, through a wall, phone call, radio and walkie-talkie (with the "kssht" when you stop talking). Pick one under Effects → Room, from the tray menu, or save it in a profile.
- **Stream tools** (Smart page): an on-stream label that shows your current voice (OBS Browser Source), a control panel with buttons for every voice, room and sound (OBS Custom Browser Dock or any browser), and links for Stream Deck, Touch Portal or Bitfocus Companion buttons. Off until you turn it on, only your own computer can use it, and every link has a secret key.
- **AI voices on Apple Silicon Macs** (M1 or newer, macOS 14+): they run on the Mac's own graphics chip, in Gaming quality so they keep up. Click an AI voice to start the free one-time download (about 1.1 GB). Making new AI voices still needs Windows with an NVIDIA card.

### Changed
- "Hear a sample" plays the voice in the room you picked.
- Small windows: the voice filters and the bottom buttons no longer get cut off.

## [0.1.2] - 2026-12-07
### Added
- **Mac version** (macOS 12+, Apple Silicon and Intel): VoiceX.app in a .dmg, with VB-CABLE for Mac included.
- **Linux version**: one-file AppImage. VoiceX makes its own virtual mic (no VB-CABLE needed) and updates itself.
- VB-CABLE (the free virtual mic by VB-Audio, www.vb-cable.com) is now included in the installer and
  installed for you, so there's no separate download. VB-CABLE is a donationware, all participations are welcome.
- Settings and the quick-start guide have an **Install VB-CABLE** button if you skipped it

## [0.1.1] - 2026-12-05
### Added
- Smooth page transitions: pages slide and fade in piece by piece
- Voice cards tilt in 3D under your mouse, with a shine that follows it
- The banner, power button and selected voice glow and pulse with your voice
- Click ripples, and gliding highlights on the category and option buttons
- Quick keys card showing your main hotkeys

### Changed
- Fresh look: gradient cards, a clearer "click to load" label on AI voices, tidier soundboard tiles
- Animations are drawn from cached pictures and pause when VoiceX is minimised, so they never affect your voice

### Security
- All downloads (AI models, voices, updates) are checked against SHA-256 fingerprints
- The app's code is shipped compiled

## [0.1.0] - 2026-12-04
### Added
- First public release: live voice changer with realistic AI voices (NVIDIA) and 14 effect voices
- 700+ meme soundboard, type to talk, recording, push-to-talk, profiles, a voice per app, in-game overlay
- Studio: change the voice of audio files and train your own AI voice
- Full / Lite installer that checks your PC, plus automatic updates

[0.1.2]: https://github.com/neevdhameliya7194-art/voicex/releases/tag/v0.1.2
[0.1.1]: https://github.com/neevdhameliya7194-art/voicex/releases/tag/v0.1.1
[0.1.0]: https://github.com/neevdhameliya7194-art/voicex/releases/tag/v0.1.0
