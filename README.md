<h1 align="center">Synfig Studio 1 6 - Open Source 2D Vector Animation Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat&labelColor=555" alt="Release 2026"></p>
​
<p align="center"><i>Synfig Studio 1 6 - vector animation, tweening, bone rigging, open source 2D</i></p>

<p align="center"><img src="./assets/cover.png" alt="Synfig Studio 1 6 on Windows, reference page banner" width="100%"></p>

<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://martanikitin.github.io/synfig-studio-1-6/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A freelance motion designer who has used Synfig Studio 1 6 for about four years, mainly on short explainer clips and character loops for small studio clients. Most projects are under a minute and get rendered straight to MP4.

## Opening question

> Q: What does a normal working day in Synfig Studio 1 6 look like for you?

Most mornings start in the canvas with the Layers panel open, blocking key poses on the timeline. The part I lean on constantly is the Parameters panel: I select a layer, change a value, and it is already keyed at the current frame. Tweening handles the in-betweens, so I spend my time on timing instead of drawing frames.

## On the workflow

> Q: How do you start a project in Synfig Studio 1 6?
​
I set the canvas size and frame rate first, because changing them later shifts everything. Then I import artwork as an SIF or SVG layer, drop the vector layers into a group, and build the rig or the shape hierarchy from there. The Canvas Properties dialog is the first thing I open, always.

> Q: What does the middle of a session look like?

Lots of scrubbing and small nudges. I keep the Timetrack panel open to drag waypoints around, and I use the Keyframes panel to jump between story beats. If something drifts, I toggle Animate Editing Mode off to check the static pose before going back in. It is repetitive, but it is where the animation actually gets good.

> Q: How do you finish and deliver a project?

I render from the Render dialog, usually to PNG sequence first so I can spot bad frames, then to MP4 through ffmpeg. Before that I check the Synfig preview at half resolution, because a full render takes long enough that a wrong frame is expensive. I keep the .sif source with the delivery folder.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Bone rigging | worth learning early |
| Onion skin | best kept at low opacity |
| Animate mode | leave it off when inspecting |
| Vector layers | keep them grouped from day one |
| Plugin ecosystem | not the point, ignore it |

## Closing question
​
> Q: What would you tell someone starting with Synfig Studio 1 6 today?

Turn on Animate Editing Mode only when you intend to key something, and turn it off the moment you are done. That single habit saves you from accidental waypoints on every layer you touch. Set your canvas frame rate before importing anything and leave it alone after that.

## Notes

Synfig Studio is an open source project distributed by the Synfig team under the GNU GPL. Windows is a trademark of Microsoft Corporation. Version 1.6 features referenced here reflect the current release as described by the project.

<!-- m:7098a8e2c4 -->
