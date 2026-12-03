<h1 align="center">Fxhome Hitfilm Express - Video Editing and Compositing Software for Windows 10/11</h1>

<p align="center"><i>Fxhome Hitfilm Express is a non-linear video editor and compositor that combines timeline editing with 2D and 3D effects work in a single application. It is built for indie filmmakers, YouTube creators, and hobbyists who want visual effects capability without a subscription. The program runs natively on Windows 10 and Windows 11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7e57c2?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fxhome Hitfilm Express on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://paaydin72.github.io/fxhome-hitfilm-express/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fxhome Hitfilm Express

Fxhome Hitfilm Express is a non-linear video editing and compositing application developed by FXhome (now part of Artlist). It puts a timeline editor and a node-free compositing workspace in the same program, so cuts, color work, keyframe animation, and layered effects happen without exporting between separate tools. Unlike subscription-only editors, it targets creators who need compositing depth on a standalone Windows install.

The program was built for short-form and indie production workflows: YouTube uploads, short films, trailers, and music videos. It reads common camera and screen-recording formats, works with footage stored on local drives, and exports to H.264, H.265, and other delivery codecs. On a typical Windows machine it sits alongside a separate audio editor or color suite, handling the picture edit and effects layer while those tools cover specialized tasks.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1809 or later) | Windows 11 64-bit |
| CPU | Intel Core i3 or AMD equivalent, 4 cores | Intel Core i7 or AMD Ryzen 7, 8 cores |
| RAM | 8 GB | 16 GB or more |
| GPU | 2 GB VRAM, DirectX 11 capable | 4 GB VRAM or more, dedicated graphics |
| Storage | 10 GB free for install and cache | SSD with 50 GB free for media and renders |
| Footage | 1080p editing at reduced preview quality | 4K editing with proxy media enabled |

## What It Does

* Edits video on a multi-track timeline with ripple, roll, and slip trimming tools.
* Composites layers in 2D and 3D space, including camera moves and depth-based parallax.
* Animates any parameter with keyframes and adjustable easing curves.
* Tracks motion points in footage and attaches text, shapes, or effects to them.
* Applies color correction, grading, and looks through a dedicated grade layer.
* Renders and exports projects to H.264, H.265, ProRes, and image sequences.
* Imports layered project files and common camera formats for direct timeline use.

## Why It's Useful

Most free editors stop at cuts and transitions. Hitfilm Express keeps going into compositing, which means a creator who needs a muzzle flash, a screen replacement, or a moving title tracked to a wall can do it in the same project instead of buying a second application or hiring the shot out.

The 3D compositing workspace is the part people notice first. You can place footage and graphics on planes, move a virtual camera through them, and get parallax that would otherwise require a full 3D package. For a YouTube channel doing explainer graphics or a short film with a handful of effects shots, that saves both money and the round trip of exporting to another program.

It also helps when footage is awkward. Mixed frame rates, phone video, screen recordings, and drone clips can all sit on one timeline, and the keyframe and tracking tools let you stabilize or anchor elements without re-shooting. The export presets cover the formats that actually get uploaded, so the last step is short.

## Getting Started

1. Download the installer from the FXhome site and run it, then launch Hitfilm Express from the Start menu.
2. On first launch, open File > New Project, name it, and set the project frame rate to match your main footage.
3. In the Project panel, click Import Media and select your clips; drag them onto the timeline in the order you want them to play.
4. Trim the clips with the razor and selection tools, then press Space to play back and check the cut.
5. Switch to the Composite shot workspace to add a title or effect layer, and confirm it appears over the footage in the viewer.
6. Choose Export from the toolbar, pick the H.264 preset for YouTube, set the output path, and start the render.

## Common Tasks

**Add a tracked title to a moving shot.** Create a composite shot, add a text layer, and use the tracker to follow a point on the footage. Parent the text to the tracked point so it sticks to the surface as the camera moves.

**Stabilize shaky handheld footage.** Drop the clip on the timeline, open the effects panel, and apply the stabilizer. Adjust the smoothing amount in the controls panel and let it analyze before previewing the result.

**Build a simple 3D camera move.** Place two or three layers in a composite shot, enable 3D on each, and offset them in Z. Animate the camera position with keyframes to create parallax between the layers.

**Export a cut for YouTube.** Open the Export tab, select the H.264 preset, set resolution to 1080p or 4K to match the project, and confirm the frame rate before starting the queue.

## FAQ

### Can Hitfilm Express open projects made in other editors?

It imports XML and EDL files from some editors, but interchange is partial and complex timelines may need manual cleanup. For most projects, exporting a flattened video or image sequence and bringing that in is more reliable.

### Does Hitfilm Express support proxy editing for 4K footage?

Yes. You can generate proxy files from the Project panel and toggle between proxy and full-resolution media while editing. This keeps playback smooth on machines that cannot decode 4K in real time.

### What is the difference between the editor timeline and a composite shot?

The editor timeline is for arranging clips in sequence. A composite shot is a nested workspace for layering, 3D, and effects, and it appears as a single clip on the main timeline.

### Can I use Hitfilm Express without an internet connection?

Yes. Editing, compositing, and export all work offline. An internet connection is only needed for downloading the installer, activating the license, and accessing any online asset or update features.

## Notes

Fxhome Hitfilm Express is a product of FXhome Limited, now part of Artlist. Windows is a trademark of Microsoft Corporation. Feature availability and system requirements may change between releases; check the vendor's official page for the current version.