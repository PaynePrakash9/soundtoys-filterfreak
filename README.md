<h1 align="center">Soundtoys Filterfreak - Resonant Filter Modulation Plugin for Windows 10/11</h1>

<p align="center"><i>Soundtoys Filterfreak is a resonant filter modulation plugin built for mixing and sound design in any VST or AAX host on Windows. Producers, mix engineers, and sound designers reach for it when a static EQ will not carry the movement they need.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Filterfreak on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://payneprakash9.github.io/soundtoys-filterfreak/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Filterfreak

Soundtoys Filterfreak is a resonant filter modulation plugin from Soundtoys, a company known for its analog-modeled effects. Rather than being a plain EQ, it pairs seven distinct analog filter styles with an envelope follower, tempo-synced LFO, and saturation drive so the filter can move on its own over time.

The plugin was built for studio work on Windows, where it runs inside a DAW or host application as a standard VST2, VST3, or AAX plugin. It sits in the same plugin folder as your other effects, loads into an insert slot, and processes whatever audio passes through it in real time. Engineers often place it on synth tracks, drum buses, and full mixes to carve motion into a part that sounds flat.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core | Quad-core or higher |
| RAM | 4 GB | 8 GB or more |
| Network | Internet connection for activation | Always-on connection for iLok Cloud |
| Storage | 200 MB free disk space | 500 MB free on a fast SSD |
| Plugin host | VST2, VST3, or AAX capable DAW | 64-bit host with VST3 support |

## What It Does

* Filters audio through seven analog-modeled filter styles, each with its own resonance character.
* Sweeps the filter cutoff automatically using a tempo-synced LFO with selectable shapes.
* Tracks the incoming signal with an envelope follower so louder passages open the filter and quieter ones close it.
* Adds saturation drive at the filter stage to thicken and color the processed signal.
* Modulates resonance, cutoff, and drive together or independently for complex movement.
* Syncs LFO rates to your project tempo so rhythmic pulsing stays locked to the beat.
* Saves and recalls presets inside the plugin so settings travel with your session.

## Why It's Useful

A static low-pass filter can only do so much. When a synth pad needs to open and close across a bar, or a drum loop needs a wah-like sweep that follows the kick, Filterfreak handles that movement without you drawing automation by hand. The envelope follower in particular means the filter reacts to the music itself, which is hard to fake with a fixed curve.

For sound design, the seven filter styles each color the signal differently, so the same sweep can sound warm and round or sharp and aggressive depending on which style you pick. Layering the saturation drive on top adds grit that plain filtering removes. That makes it a single plugin for jobs that would otherwise take a filter plus a separate distortion plus automation lanes.

It also keeps CPU use modest, so you can place several instances across a mix without the session grinding to a halt. Engineers routinely leave one on a bus and one on a lead, adjusting each in the moment rather than committing to printed automation.

## Getting Started

1. Run the Soundtoys installer and let it place the plugin in your VST3 and VST2 folders, then restart your DAW so it rescans.
2. Authorize the plugin through iLok Manager, either to a physical iLok key or to iLok Cloud.
3. Insert Filterfreak on an audio or instrument track by opening the DAW plugin browser and choosing it from the Soundtoys folder.
4. Pick a filter style from the Style menu, then drag the Cutoff knob to a setting that sits well with the source.
5. Set the LFO rate to Sync and choose a note value so the sweep matches your project tempo.
6. Play the track back and confirm the filter moves by watching the Cutoff knob animate or hearing the sweep.

## Common Tasks

**Add a rhythmic filter sweep to a synth pad.** Insert Filterfreak on the pad track, choose a low-pass style, set the LFO to Sync at a quarter note, and raise the Mod Depth until the cutoff visibly sweeps. The pad will pulse in time with the project.

**Make a drum bus duck around the kick.** Switch on the envelope follower, set its source to the drum bus input, and dial the sensitivity until kick hits pull the cutoff down. The result is a pumping motion that stays glued to the groove.

**Give a bassline analog grit.** Pick one of the warmer filter styles, raise the Drive control until you hear saturation, and back the Cutoff off slightly. The bass gains harmonics without losing its fundamental.

**Automate a filter style change in a session.** Open the Style menu on the plugin window, choose a different filter model, and save the setting as a preset so you can recall it later. You can also assign Style changes to a DAW macro if your host supports it.

## FAQ

### Does Filterfreak work as a VST3 plugin on Windows 11?

Yes. The installer places both VST3 and VST2 builds, plus AAX for Pro Tools, and all of them run on Windows 10 and 11 in 64-bit hosts.

### Can the LFO sync to my project tempo?

Yes. Set the LFO rate control to Sync and choose a note division, and the sweep will lock to the DAW tempo grid instead of running free.

### What is the envelope follower used for?

The envelope follower reads the level of the incoming audio and moves the filter cutoff in response, so loud transients open or close the filter automatically without drawn automation.

### Do I need an iLok USB key to authorize Filterfreak?

No physical key is required, though one is supported. You can authorize to iLok Cloud or to a connected iLok instead, depending on your setup.

## Notes

Soundtoys and Filterfreak are trademarks of Soundtoys, Inc. This page is an independent description and is not affiliated with or endorsed by Soundtoys. Plugin formats and host compatibility follow the vendor's published specifications.