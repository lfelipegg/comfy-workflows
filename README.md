# ComfyUI workflows · Krea 2 & MiniMax H3

**20 photo workflows · 19 video workflows**

[Installation](docs/installation.md) · [Models](docs/models.md) · [Custom nodes](docs/custom-nodes.md) · [Troubleshooting](docs/troubleshooting.md)

Make a still, change one detail, or use it to direct a shot with sound. The video collection follows a take from its first frame through continuations, alternate endings and local repairs. Each guide includes a prompt to try, the saved settings and a link to the editable ComfyUI graph.

> [!IMPORTANT]
> **Check dependencies before downloading weights.** The six [Interactive Krea editions](workflows/krea-2/photo/README.md#interactive-director-studio) need a build of [LFGG Nodes](docs/custom-nodes.md#lfgg) with `LFGG_DirectorStudio`. The other 14 photo graphs and the 14 video graphs through 05 use public node packs. **H3 Video 05C, 05D, 06, 07 and 07B** need [local extensions](docs/custom-nodes.md#local-extensions) that are unavailable here. The [model guide](docs/models.md) flags local filenames and unverified weights, including the SeedVR2 repack used by Krea 01.

## Quick start

1. Pick a first run. [H3 Photo 01](workflows/minimax-h3/photo/README.md#01) makes a still from text with one custom pack. [H3 Video 04](workflows/minimax-h3/video/shots.md#04) makes a short clip with sound from text alone. Both open with the writing assistant off.
2. [Set up ComfyUI and LFGG](docs/installation.md). Check the [node list](docs/custom-nodes.md) for that file and install its [model set](docs/models.md). Graphs with Prompt Composer need a small local configuration even for plain text.
3. Open the guide's JSON link, download the raw file from GitHub and drop it on the ComfyUI canvas. Select your installed weights and replace any sample image names. Save a working copy.
4. Enter the example prompt. In Interactive Director Studio, choose **Open Studio**, review the prompt and click **Apply** before **Run**. In graphs with a **Final** pause, press **Run**, review the draft and click **Continue** to render. For video, check both the MP4 and [saved take](workflows/minimax-h3/video/shots.md#save-a-take) before changing the seed.

## Which workflow should I use?

| I want to… | Start here | Why |
| --- | --- | --- |
| Make a portrait in window light | [Krea 01](workflows/krea-2/photo/README.md#01) or [H3 Photo 01](workflows/minimax-h3/photo/README.md#01) | Compare Turbo with restoration against a native 4 MP P-H3 image. |
| Arrange objects or photograph packaging | [Krea 02](workflows/krea-2/photo/README.md#02) | Describe placement, materials and exact lettering separately. |
| Change a garment or remove clutter | [Krea 03](workflows/krea-2/photo/README.md#03), [04](workflows/krea-2/photo/README.md#04) or [H3 Photo 03](workflows/minimax-h3/photo/README.md#03) | Edit one source by instruction. Try [RAW 05](workflows/krea-2/photo/README.md#05) if Turbo resists the change. |
| Enlarge a finished photo | [Krea 06](workflows/krea-2/photo/README.md#06) | Resample at low denoise, then decide whether to restore texture. |
| Animate one still or invent the whole shot | [Video 01](workflows/minimax-h3/video/shots.md#01) or [04](workflows/minimax-h3/video/shots.md#04) | Choose a guided opening or start entirely from words. |
| Combine a person, wardrobe and location | [02](workflows/minimax-h3/video/shots.md#02) or [02C Studio](workflows/minimax-h3/video/shots.md#02c) | Give each image a role. Use [02B](workflows/minimax-h3/video/shots.md#02b) for two leads sharing a prop. |
| Hit an ending or a middle pose | [03](workflows/minimax-h3/video/shots.md#03) or [03B](workflows/minimax-h3/video/shots.md#03b) | Supply two endpoints or a timed storyboard. |
| Carry motion and sound into another shot | [05](workflows/minimax-h3/video/finishing.md#05) or [05 Studio](workflows/minimax-h3/video/finishing.md#05-studio) | Reuse a saved H3 take. Keep the original reference pictures. |
| Branch a movie, refine a shot or repair a face | [Movie and finishing guide](workflows/minimax-h3/video/finishing.md) | Check the required source files first. These five graphs depend on local tools. |

## Workflow catalog

**[Krea 2 · Photo](workflows/krea-2/photo/README.md)** uses Turbo for generation, instruction edits and low-denoise refinement, Kroma for still life and RAW for guided edits. Each graph has a second sampling pass and a switchable SeedVR2 finish.

**[MiniMax H3 · Photo](workflows/minimax-h3/photo/README.md)** uses Pruna's standalone P-H3 image weights. Its two files cover text-to-image and one-picture instruction editing. The numbering matches the corresponding Krea tasks.

**[MiniMax H3 · Video](workflows/minimax-h3/video/README.md)** includes [12 ways to start a shot](workflows/minimax-h3/video/shots.md) and [7 ways to work with existing footage](workflows/minimax-h3/video/finishing.md). The video catalog links every JSON and maps which outputs can feed another graph.

### Which edition should I use?

Each Krea 2 photo task has three editions with the same saved image settings.

- **Original** takes your prompt directly with **Use LLM** off.
- **[Director Studio](workflows/krea-2/photo/README.md#director-studio)** pauses a run for browser review. Choose **0 Manual** to keep the review step and skip the writer.
- **[Interactive Director Studio](workflows/krea-2/photo/README.md#interactive-director-studio)** lets you develop and save a draft before queuing, compare options in Gallery and apply the approved wording to the graph.

**[MiniMax H3 Video](workflows/minimax-h3/video/shots.md#director-studio)** offers Studio versions of the six starters and [continuation 05](workflows/minimax-h3/video/finishing.md#05-studio). Original 05 takes your continuation prompt directly. The face tools use separate tracking and approval panels.

## Hardware and limits

- Development used Windows, an RTX 5090 with 32 GB VRAM and about 192 GB system RAM. That describes one setup. There is no measured minimum for this collection. The published copies have been checked structurally, without a clean-install render test.
- Start at the saved 1 MP video budget and five requested seconds in an original. More frames, larger references and restoration can raise memory use. Each movie cut keeps a full copy of the movie. Reserve disk space for states and versions.
- Reference images and frame guides can drift. Check hands, lettering, speech and the frames around every join. Keep paired originals for later work. A repaired MP4 has no matching full-frame H3 state.
- This repository contains workflow JSON and guides only. Supply your own images, model files, node packs and any local writing service. Review each dependency's terms before use.

## Credits

Built with [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and [LFGG Nodes](https://github.com/lfelipegg/comfyui-lfgg-nodes). Thanks to Krea, lodestones, MiniMax, Pruna AI, TenStrip, the SeedVR2 team and the maintainers of the [models](docs/models.md) and [custom nodes](docs/custom-nodes.md) used here. The VRGDG face-fix workflow informed the separate 07B experiment.
