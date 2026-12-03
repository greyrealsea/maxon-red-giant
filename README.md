<h1 align="center">Maxon Red Giant - VFX and Motion Graphics Plugin Suite for Windows 10/11</h1>

<p align="center"><i>Maxon Red Giant is a collection of plugins that adds particle effects, color grading, lens flares, and animated text to the video editing software you already use. Editors and motion designers reach for it when a cut needs visual polish that the host application does not provide on its own.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6366f1?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Maxon Red Giant on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://greyrealsea.github.io/maxon-red-giant/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Maxon Red Giant

Maxon Red Giant is a plugin suite for video editing and compositing applications, published by Maxon. Unlike standalone VFX programs that ask you to export clips and round-trip them through a separate tool, it installs directly into host applications such as Adobe Premiere Pro and After Effects, DaVinci Resolve, and several others, so its effects appear on the same timeline you are already editing.

The suite was built for the everyday work of finishing video: grading a flat camera image, adding a light streak to a night scene, animating a title, or scattering sparks from an impact. On Windows it registers with each supported host at install time, and the individual tools show up as effect categories inside those programs. Project files stay where they always are, and the plugins travel with them as long as the same suite version is installed.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 21H2 or later) | Windows 11 64-bit |
| CPU | Intel or AMD 64-bit quad-core | 8-core Intel or AMD processor |
| RAM | 8 GB | 16 GB or more |
| GPU | OpenGL 2.0 capable card with 2 GB VRAM | Dedicated GPU with 4 GB or more VRAM |
| Storage | 4 GB free for the suite and presets | SSD with 8 GB free for cache and renders |
| Host application | One supported host at a current release | Two or more supported hosts, kept up to date |

## What It Does

* Generates particle systems for smoke, fire, sparks, and debris directly on the timeline.
* Grades footage with color correction, film emulation, and look-building controls.
* Draws lens flares and light streaks that respond to the brightness of the source footage.
* Animates text with preset titles and transitions that can be retimed and restyled.
* Warps and distorts footage for transitions, cleanup, and stylized effects.
* Renders effect previews inside the host application so changes can be judged without exporting.
* Saves customized looks and presets so they can be applied to other clips in a project.

## Why It's Useful

Video editors often hit a wall when a clip needs something their host application cannot easily produce. A practical example is a night scene that needs a light source to feel real: adding a believable lens flare by hand means animating several layers and matching them to the camera move, while Red Giant lets you place a flare and have it track the footage automatically. The same applies to particle work, where a few sparks or drifting embers can turn a flat shot into something cinematic without a dedicated simulation tool.

Color work is another place where the suite earns its keep. Footage from mirrorless cameras often arrives flat and low-contrast, and the grading tools in Red Giant give editors a set of looks and corrections that can be applied and adjusted quickly. For teams that deliver on a schedule, having those controls inside the editing application saves the export-and-reattach step that standalone grading tools require.

Text and transitions round out the picture. Titles that would otherwise take a motion graphics session to build can be dropped in from a preset library, then adjusted to match a brand or an edit. Because everything lives in the host application, the results stay in the project file, which keeps collaboration simpler when another editor opens the same timeline.

## Getting Started

1. Download the Red Giant installer from the Maxon website and run it on the Windows machine that has your editing software installed.
2. Follow the installer prompts, accepting the default plugin locations for each host application you use.
3. Open your host application and create or open a project, then confirm the Red Giant effects appear in the effects panel.
4. Apply one effect to a test clip, such as a lens flare or a color look, and scrub the playhead to see the preview update.
5. Open the effect controls, adjust one parameter, and save the result as a preset to confirm the suite is writing settings correctly.

## Common Tasks

**Add a lens flare to a night shot.** Select the clip in your timeline, open the effects panel, and choose a flare preset from the Red Giant category. Position the flare source over the bright area and let the tracker follow the camera movement.

**Grade a flat camera image.** Apply a color correction effect to the clip and open its controls. Set the input profile for your camera, then adjust contrast and saturation until the image sits where you want it.

**Animate a title.** Drop a text preset onto a title clip, then open the effect controls to change the wording, font, and timing. Retime the animation by dragging the keyframe markers in the timeline.

**Scatter particles from an impact.** Apply a particle effect at the point of impact, choose a preset such as sparks or dust, and set the emitter position. Adjust the particle count and lifetime to match the energy of the shot.

## FAQ

### Can I use Red Giant with more than one editing application on the same PC?
Yes. The installer registers the plugins with each supported host it finds, so Premiere Pro, After Effects, and Resolve can all use the suite from a single installation.

### Do the effects render on the GPU or the CPU?
Most effects use the GPU for preview and rendering, which is why a dedicated graphics card is recommended. Some particle and simulation effects fall back to the CPU depending on the host and settings.

### Will projects made with Red Giant open on a machine without it?
The project opens, but the effect instances will show as missing until the suite is installed on that machine. Keep the same version installed across a team to avoid mismatches.

### Can I move presets and looks between computers?
Yes. Custom presets are saved to a user folder that can be copied to another machine, and the Maxon account system can sync some library content between installations.

## Notes

Maxon Red Giant is a commercial product of Maxon Computer GmbH. Windows is a trademark of Microsoft Corporation. Adobe Premiere Pro, After Effects, and DaVinci Resolve are trademarks of their respective owners. Feature availability varies by host application and suite version.