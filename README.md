<h1 align="center">Sonible Smart Eq 4 - AI-Assisted Equalizer Plugin for Windows 10/11</h1>

<p align="center"><i>Sonible Smart Eq 4 is an equalizer plugin that uses AI-assisted profile matching to shape mixes quickly. It is built for music producers, mix engineers, and studio owners working in Windows DAWs who want a fast starting point for tonal balance.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Sonible Smart Eq 4 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://virginia8519.github.io/sonible-smart-eq-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Sonible Smart Eq 4

Sonible Smart Eq 4 is an equalizer plugin from Sonible, an Austrian audio software company, designed to run inside a digital audio workstation on Windows. What sets it apart from conventional equalizers is its profile-based approach: instead of only drawing curves by hand, you can load a reference and let the plugin propose a correction curve that matches your track toward that target. It also includes genre presets, group-aware processing for multichannel material, and a real-time spectrum analyzer so you can see what you are hearing.

The plugin was built for studio mixing and music production sessions where speed and reference matching matter. On Windows it loads as a VST3 or AAX plugin inside hosts such as Cubase, Ableton Live, Studio One, Reaper, or Pro Tools, and it works on individual tracks as well as on buses and full mixes. Because it is a plugin rather than a standalone application, it sits alongside your existing compressors, reverbs, and metering tools rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU or network | Display capable of 1280x800 | Display capable of 1920x1080 |
| Storage | 500 MB free for plugin files | 1 GB free on an SSD |
| Host | VST3 or AAX compatible DAW | Recent 64-bit DAW with VST3 support |

## What It Does

* Loads a reference profile from a file or from a captured audio source to propose a matching EQ curve.
* Applies genre-based presets that set a tonal starting point for common styles of music.
* Analyzes incoming audio in real time and draws the result on a live spectrum display.
* Groups multiple channels so a linked EQ decision carries across a multichannel or stem set.
* Adjusts individual bands on top of the suggested curve so you can refine the automatic result.
* Compares the processed signal against the dry signal with a bypass toggle for quick A/B checks.
* Saves and recalls user profiles so a tonal target can be reused across a project.

## Why It's Useful

Mixing a track from scratch often starts with a blank equalizer and no clear target, which can lead to hours of guessing. Smart Eq 4 shortens that phase by suggesting a curve based on a reference or a genre, giving you a usable starting point that you can then adjust by ear. For people who are still learning to hear frequency balance, seeing a proposed curve next to the live spectrum makes the relationship between what they hear and what they see much clearer.

Reference matching is also handy when you are working on a series of tracks that need to sit together, such as an EP or an album. Loading the same profile on several sources keeps the tonal direction consistent without requiring you to rebuild the same curve manually each time. For multichannel work, the group-aware processing means you do not have to repeat the same moves on every channel by hand.

Finally, the plugin removes some of the risk of over-equalizing. Because the automatic suggestion is a starting point rather than a final answer, you stay in control, and the bypass comparison lets you confirm that what you did actually improved the sound rather than just changing it.

## Getting Started

1. Download the Smart Eq 4 installer from the Sonible website and run it, choosing the VST3 and AAX formats your DAW supports.
2. Open your DAW and rescan plugins, then insert Smart Eq 4 on a track or bus.
3. Click the profile area and either load a reference file or select a genre preset that fits the material.
4. Press the analyze button and let the plugin capture a few seconds of audio so it can propose a curve.
5. Adjust the suggested bands to taste, then toggle bypass to compare the processed and dry signals.
6. Save the result as a user profile if you want to reuse the same tonal target later.

## Common Tasks

**Match a track to a reference song.** Load the reference audio into the profile slot, press analyze, and let the plugin draw a suggested curve. Refine the low and high bands by hand, then bypass to confirm the match sounds closer than the dry signal.

**Start a mix from a genre preset.** Open the preset menu, pick a genre that fits the track, and apply it. Use the resulting curve as a tonal baseline before adding your own band moves.

**Process a multichannel or stem set.** Enable group mode, add the channels you want linked, and apply the profile once. The same correction carries across the group so the stems stay consistent.

**Reuse a tonal target across a project.** After dialing in a curve you like, save it as a user profile. Load that profile on the next track and adjust only the bands that need it.

## FAQ

### Can Smart Eq 4 run as a standalone application?
No, it is a plugin and needs a VST3 or AAX compatible host such as Cubase, Ableton Live, Studio One, Reaper, or Pro Tools to load.

### Does the automatic curve replace manual equalization?
No, it proposes a starting point. You still adjust bands by hand, and the bypass toggle lets you compare the processed and dry signals.

### Can I use my own audio as a reference profile?
Yes, you can load an audio file or capture a source and let the plugin analyze it to build a matching curve.

### Does Smart Eq 4 support multichannel processing?
Yes, group mode lets you link several channels so a single profile and correction apply across the whole set.

## Notes

Sonible Smart Eq 4 is a commercial plugin from Sonible. Windows, VST3, AAX, and the DAW names mentioned are trademarks of their respective owners. Feature availability and host compatibility can differ between plugin versions, so check the Sonible release notes for your installed build.