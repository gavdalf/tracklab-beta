# TrackLab (working name) · Public beta

**AI-assisted 2D tracking, camera solving and surface tracking inside Nuke, running on your own Mac.**
Made by **Gavin Whittaker**.

> **Beta.** TrackLab is free to download and use while it's in beta. "TrackLab" is a temporary name, and the final
> product may be called something else. Expect rough edges, and please [report anything odd](../../issues).

[![Watch the TrackLab showcase](images/showcase.jpg)](https://youtu.be/_RL8ipZGIsY)

**Watch:** [Showcase (1:33)](https://youtu.be/_RL8ipZGIsY) · [Narrated demo (3:05)](https://youtu.be/MpX2XzgC_3g) · [Tutorial: Gaussian splats, start to finish (4:49)](https://youtu.be/QibGtBuPHrA)

---

## What it does

- **2D tracking.** A TrackLab tab on Nuke's own Tracker fills your tracks with CoTracker3, a neural point tracker.
  It's strongest where Nuke's tracker struggles: occlusion, motion blur, and points that leave the frame for a while.
- **Camera solve.** A CameraSolve node solves a moving shot and makes ordinary Nuke nodes from it: a Camera, a point
  cloud, an undistort and redistort pair for the lens, and a scene to render through.
  - After the solve you can set the ground, place cards on walls and roofs, and set the origin and scale. A check grid
    shows on the plate.
  - Make splat trains a Gaussian splat of the shot in about a minute. [Watch the tutorial](https://youtu.be/QibGtBuPHrA).
- **Surface tracking.** Draw a roto around a surface on one frame and press Track. Whatever you paint or place on that
  frame then sticks to the surface for the whole shot.
  - Flat surfaces (a wall, a screen, a sign) give a CornerPin.
  - Surfaces that bend (a face, skin, cloth) give an STMap for each frame.
  - Plug any matte into the Matte input, for example a key, a roto or a Matte Hatter matte, and the patch sits behind
    hands and hair.
  - Prefer ordinary nodes? Create CornerPin and Create STMap setup build a stabilise, paint, restore round trip
    beside the node, held still on any frame you choose. Every press makes a new numbered set.

Everything runs locally on your Mac's GPU. Nothing is uploaded anywhere.

## Requirements

| | |
|---|---|
| Mac | Apple Silicon (M1 or later), macOS 14 or later |
| Nuke | Nuke 17 for everything. Nuke 14.1 runs the 2D tracking and surface tracking only. |
| Memory | 16 GB is enough for 2D tracking. Surface tracking and the camera solve need about 14 to 20 GB free, so **32 GB or more** is recommended. TrackLab checks before each job and tells you if there isn't enough. |
| Disk | About 4 GB for the install, plus a few GB of temporary cache while a job runs (up to about 15 GB for a long 4K shot). It follows the disk cache in Nuke's Preferences, or set **Cache folder** under Advanced ([details](docs/USER-GUIDE.md#cache-folder)) |

## Download

**[⬇ Download TrackLab 0.6.8 beta for Mac (Apple Silicon, 2.9 GB)](https://huggingface.co/Kyloe18/tracklab-beta/resolve/main/TrackLab-0.6.8-3d-arm64.pkg)**

SHA-256: `cf87f5ea54de853c1683cba17a9bf3306e2fe6e163887d0b6f9dafff014d0433`

The download is large because it includes the AI models. All releases and their notes are on the
[Releases page](../../releases).

## Install

1. **Quit Nuke.**
2. Double-click the downloaded `.pkg` file.
3. The installer is signed and notarised by Apple, so macOS opens it normally. (0.6.5 wasn't: if you were blocked
   before, download the latest again.)
4. Follow the installer. It installs for your user only, into `~/Library/Application Support/TrackLab`, and adds one
   marked block to `~/.nuke/init.py`. The rest of that file is left alone.
5. Start Nuke. A **TrackLab** menu appears in the menu bar.

To **update**, run a newer installer over the top. It keeps your Nuke setup.

## Quick start

- **2D:** select a Read node, choose **TrackLab → New tracker**, add points with the Tracker's own add-track button, then
  press **Track** on the TrackLab tab.
- **Camera solve (Nuke 17):** save your script, select the Read and choose **TrackLab → New camera solve**. Roto
  anything that moves into the Mask input, then press **Solve**. The status gives a verdict: Good, Check or Bad.
- **Surface:** save your script, go to a clear frame, select the Read and choose **TrackLab → New surface**. Connect a
  Roto of the surface to **TrackShape**, press **Track**, then press **Make paint setup** and paint.

The full step-by-step guide is in **[docs/USER-GUIDE.md](docs/USER-GUIDE.md)**.

## Uninstall

Quit Nuke, then double-click **Uninstall TrackLab.command**. To find it, use Finder's **Go → Go to Folder** and paste
`~/Library/Application Support/TrackLab`. It puts `~/.nuke/init.py` back the way it was and removes TrackLab.

## Feedback

This is a beta, and your reports shape it. Please [open an issue](../../issues) with:

- your Mac model and memory;
- your Nuke version;
- what you did, and what the TrackLab status line said;
- a screenshot, if you can.

## Terms

TrackLab is free to use on any project, including paid work, while it's in beta. It isn't open source. See
[LICENSE.md](LICENSE.md).

---

TrackLab is built on [CoTracker3](https://co-tracker.github.io/) and [VGGT](https://vgg-t.github.io/) from Meta AI and
the University of Oxford. Nuke is a trademark of The Foundry, and TrackLab isn't affiliated with The Foundry.

© 2026 Gavin Whittaker
