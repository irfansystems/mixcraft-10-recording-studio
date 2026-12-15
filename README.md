<h1 align="center">Mixcraft 10 Recording Studio - Multitrack Audio and MIDI Workstation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6366f1?style=flat" alt="Release 2026"></p>

<p align="center"><i>Mixcraft 10 Recording Studio - multitrack recording, loop library, MIDI sequencing, virtual instruments</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Mixcraft 10 Recording Studio on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🖱️ Windows Install Guide</h2>

<p align="center">
  <a href="https://irfansystems.github.io/mixcraft-10-recording-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-clip gain envelopes in the Mixcraft timeline, editable by dragging the clip header handle or via the Sound tab for any audio or MIDI clip.
* Improved the Melodyne-compatible pitch editing view so note blobs redraw immediately after tempo changes instead of waiting for the next playback pass.
* Fixed an issue where rendered stems from the Mix Down to Stems dialog dropped the master bus effects on projects using a sidechain on the reverb send.
* Updated the bundled VST3 host to scan plug-ins in 64-bit paths only, which cut cold-start scan time on machines with large plug-in folders.
* Removed the legacy 32-bit DirectX effect wrapper from the Preferences list; existing projects that referenced those effects now show a missing-effect placeholder.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 10.6 | 2026-02-18 | Clip gain envelopes, plug-in scan speedup, stem render fix |
| 10.5.2 | 2025-12-09 | MIDI note audition fix, loop library reindex, VST3 stability |
| 10.5.1 | 2025-10-27 | Click track count-in repair, WASAPI buffer defaults, toolbar layout |
| 10.5 | 2025-09-15 | New loop packs, tempo mapping, mixer meter refresh |
| 10.4.3 | 2025-07-02 | Crash on long recordings fixed, WAV export metadata, installer cleanup |

## Core features

* Records multiple audio tracks at once through WASAPI, ASIO, or waveRT drivers with per-track input monitoring.
* Arranges audio and MIDI clips on a timeline with looping, punch-in, and automatic crossfades.
* Includes a searchable loop library with key and tempo tagging plus drag-and-drop placement on the timeline.
* Sequences MIDI with quantization, note velocity editing, and a piano roll view.
* Ships with virtual instruments including acoustic piano, electric piano, drums, and a subtractive synthesizer.
* Provides track effects racks with EQ, compression, reverb, delay, chorus, and amp modeling.
* Mixes down to WAV, MP3, FLAC, OGG, and WMA, with separate stem export and audio CD burning.
* Saves projects in the Mixcraft project format (mx10) with automatic versioned backups in the project folder.

## Migration from previous versions

Projects saved in Mixcraft 9 open in Mixcraft 10 and are converted to the mx10 format on first save; the original files are left untouched, so you can still open them in version 9 if you need to. Custom control surfaces, plug-in collections, and keyboard shortcuts now live under the Mixcraft 10 folder in your Windows user profile rather than sharing the version 9 location, and the legacy 32-bit DirectX effect wrapper is no longer available, so projects that used it will show missing-effect placeholders until you substitute a VST equivalent.

Before upgrading, export any custom loop library tags and copy your v9 project folder to a backup drive or cloud folder. Then install Mixcraft 10 alongside version 9, let it finish the plug-in scan, and use the Import Settings option in Preferences to pull over your audio device configuration, key bindings, and control surface definitions. After that you can point Mixcraft 10 at your existing loop and project folders from the Library and Project tabs.

## FAQ

### Do Mixcraft 10 projects open in older versions?

No. Files saved as mx10 cannot be opened by Mixcraft 9 or earlier. If you need to hand a session to someone on an older version, mix down to WAV stems or export each track as a separate audio file from the Mix Down dialog.

### Why do some effects show as missing after opening an old project?

Mixcraft 10 dropped the 32-bit DirectX effect wrapper, and a few old bundles are not installed by default. Click the placeholder in the effects rack to see which effect is expected, then add a VST equivalent and re-save the project.

### Where does the loop library get stored now?

The bundled loops install to the Mixcraft 10 folder under your Windows user profile, and user-added loops stay wherever you put them as long as that folder is registered in the Library tab. Re-indexing from the Library menu rescans both locations.

### Can I keep using my USB control surface?

Yes, as long as it is a Mackie Control, HUI, or generic MIDI surface. Copy the surface definition over with Import Settings, or recreate it from the Control Surfaces page in Preferences, then confirm the MIDI input is enabled in the same dialog.

## Notes

Mixcraft is a trademark of Acoustica, Inc. Windows is a trademark of Microsoft Corporation. Plug-in formats and third-party instrument names referenced here belong to their respective owners. Feature availability can differ between point releases, so check the release notes bundled with each download.

<!-- m:65f9d7c281 -->
