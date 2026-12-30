# Rigmanager Assist

English | [日本語](README.md)

Rigmanager Assist is a Windows application that automatically helps you build guitar tones on the KEMPER Profiler. It listens to a reference track and the return of your reamped DI, and operates Rig Manager automatically, adjusting amp / cabinet / effect parameters to get closer to the reference tone.

All control is done through Rig Manager's screen (mouse automation and screen reading). No MIDI is used.

The display language can be switched between Japanese and English in the settings tab (logs included).

## Main features

### Foundation Ranking (amp + cabinet combination ranking)

The combinations of amp (rig) and cabinet that form the foundation of your tone are ranked by measured score.

- Every time you run Rig+Cab Base Judge (from reference analysis through cabinet adjustment), the rig name, cabinet name, and overall score are recorded in the ranking
- The overall score is the average of the amp-adjustment and cabinet-adjustment closing scores. Cabinets are selected not only by similarity but also by how close the distortion grain is
- Point it at a folder and it auditions the rigs / cabinets in that range automatically, searching for the combination closest to the reference
- The ranking is saved, so you can judge several candidates and compare afterwards which combination came closest. Which one becomes your main tone is for your ears to decide

The core of this software is narrowing down "which amp and cabinet combination is closest to this song" with both measurement and your ears, not guesswork.

### More

- Three tone modes — Backing / Lead / Clean — change how the spatial effects (delay / reverb) are steered
- Drive / EQ / chorus / phaser / flanger / delay / reverb are selected and adjusted automatically. Candidates that do not meet the adoption criteria are left adjusted but bypassed, so you decide whether to enable them
- A coordinate check tour lets you verify and re-register the operation coordinates for your own screen environment

## Download

Download the latest version from the [**Releases page**](https://github.com/freemanmusic/rigmanager-assist/releases/tag/v1.1.29).

- **Rigmanager.Assist.v1.1.29.Setup.exe** — the installer. Everything needed is included; this one file completes the setup
- **auto-rig-user-manual.pdf** — user manual (PDF, Japanese)
- **auto-rig-user-manual-en.pdf** — user manual (PDF, English)

## Requirements

- Windows 11
- A DAW (for reference playback and reamp recording)
- Rig Manager 4.3.20 / 4.3.21 (verified in one developer environment. With 4.3.21, Rig+Cab Base Judge also completed without coordinate misalignment, with 0 OCR failures, 0 name-check failures, and normal drag adjustment; PROFILER OS 14.2.4. This is not a guarantee for all environments, and re-registering coordinates may be necessary depending on your environment)
- KEMPER Profiler (Rack / Head / Stage, PROFILER OS 14.2.4)
- An audio interface

Python is bundled with the installer, so no prior installation is needed (it is installed automatically if missing). Installation works offline.

Recommended display environment: 1920×1080 resolution, Windows scaling 100%, Rig Manager maximized.

## Installation

1. Double-click `Rigmanager.Assist.v1.1.29.Setup.exe`
2. Follow the on-screen instructions. The application and required packages are installed automatically, and a "Rigmanager Assist" shortcut is created on the desktop and in the Start menu (no administrator rights required)
3. Launch from the shortcut from then on

For detailed usage, see the user manual (PDF) attached to the Releases page.

## Notes

- The application does not save rigs automatically. After it finishes, save the tone you like manually in Rig Manager. When doing so, **never press Replace Rig** at the bottom right (it overwrites the original rig)
- Do not touch the mouse or keyboard while it is running (the application is operating Rig Manager)
- Wah / compressor / noise gate / pitch shifter are never inserted or auto-adjusted by the application

## Support

This software is released free of charge, with no warranty and no support.
Please check the requirements (Windows 11 / Rig Manager 4.3.20 / 4.3.21 (verified in one developer environment) / PROFILER OS 14.2.4 / KEMPER Profiler, etc.) and use it at your own risk.
It may stop working due to Rig Manager updates or similar changes.

---

Rigmanager Assist — Powered by freeman music
