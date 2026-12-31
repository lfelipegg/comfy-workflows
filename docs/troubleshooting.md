# Troubleshooting

[Collection](../README.md) · [Installation](installation.md) · [Models](models.md) · [Custom nodes](custom-nodes.md)

## The graph opens with missing nodes

Read the exact node ID in the warning and check the [pack table](custom-nodes.md). Open the affected subgraph too. For missing **PH3ImageConditioning**, **CustomCombo**, **SeedNode**, **LatentUpscaleModelLoader** or **SeedVR2TemporalChunk**, check your ComfyUI core version. If a custom node is installed but missing, check the first import error at startup and whether the browser loaded the pack's scripts.

If **LFGG_DirectorStudio** is missing, install the [LFGG build with the Interactive editor](custom-nodes.md#lfgg). If the node loads but **Open Studio** is missing, check that the backend and browser extension come from the same build and reload the page.

**LoadH3MovieCut**, **LoadH3StudioCut**, **LoadH3RefineTake**, **H3ReviewFaceTrack** and **H3LTXFaceRepair** identify [local dependencies](custom-nodes.md#local-extensions). The single panel in 07 is intentional. No public pack in this collection replaces those controls.

## Missing weights

- **Value not in list** usually means a saved filename differs from the local dropdown. Check subfolders, case and path separators. Select the exact variant in [Models](models.md). Leave optional LoRA rows empty. Krea 03–05 still require their separate Identity Edit loader.
- **SeedVR2 fails before the base image renders.** The photo switch loads its selected path lazily, but preflight can validate both connected loaders. In a working copy, set **Use SeedVR2** or **Use native SeedVR2** off. If the loader still blocks validation, disconnect the restoration output from the switch's optional `on_true` socket. Leave the decoded base on `on_false`. Reconnect before enabling restoration.
- **An unused image won't validate.** A reference-count switch controls which images reach the model. The loader itself may still check for a file. Choose a valid still in each unused slot and leave the count unchanged.
- **07B flags duplicates.** Its lookup uses basenames across registered roots. Check for two copies of the same named file in that model category.

## The prompt looks wrong or the writer fails

| Symptom | What to check |
| --- | --- |
| Plain text fails with a missing library error | [Configure Prompt Composer](installation.md#configure-lfgg). Check the CSV header, absolute paths and wildcard directory. |
| Prompt Assistant cannot find a model or skill | Refresh the server list. In Krea Studio, replace the saved local model in the concept and main writers. Check vision support for photo inputs. In Krea originals 01 and 02, configure the requested skill or clear that field. To skip writing, use [manual mode](installation.md#optional-writing-assistant). |
| Interactive asks for an approved prompt | On 03–06 choose **Review source** first. Review the final wording and click **Apply** before **Run**. Saving a draft alone leaves the applied prompt unchanged. |
| Interactive cannot open a picture as a new edit | Check the profile, folder and exact [template filenames](installation.md#interactive-templates). For a retained source from a different installation, import the Studio project or choose the original picture at 11 and review it again. |
| The Studio draft has old details | Set Final to **Pause**. **Keep** can bypass the new draft. Reset Ideas to **Pass** unless requesting concepts. Replace saved role details and constraints as well as pictures. |
| Nothing happens after the draft | Look for an active **Ideas** or **Final** review. Edit there and press **Continue** once. Check the Pixaroma browser extension if controls are missing. A direct API run cannot reproduce these browser stops. |
| Rerolling changes too many things | Keep the final wording and source fixed. Vary the generation seed alone. In Krea fix both sampler seeds. In 05 the CRT seed chooses a file. Change **B seed** to vary the action. |

## The picture or motion drifts

For **Krea**, compare the decoded base before judging restoration. If an object survives removal, name its shadow and the surface underneath. If the rest of the image shifts, return to the original source, limit the request to one change and check the crop. In 06, use a caption of the finished picture.

For **H3**, count active pictures in connection order. Check the opening crop if the first pose is wrong, and watch for wardrobe or scenery leaking from an anchored subject. In 03B, compare with the middle guide off at the same duration and seed. An endpoint guides composition without guaranteeing an exact match.

## The MP4 exists but I cannot continue

1. Check the [CRT path](installation.md#4-keep-the-outputs-together) and backend log. A state write can fail separately from the video save. Search the server's working directory as well as the configured output root.
2. In 05, select the folder containing the state file. CRT filters and sorts compatible states. Index 0 picks the first, and moving files can change the selection. Preview the name and last second before a full run.
3. **A standalone CRT state** supplies 05. **A movie-bound state** also lets the local tools verify the MP4. Avoid renaming or pairing files by number. A joined 05 video contains A + B while its CRT state covers B only.
4. If you have the local tools, try **05D** to rebuild motion from an eligible MP4. Use **06 → Reconstruct MP4** with **Review prompt and pictures** for an unpaired native standalone shot. Native 07 needs verified AV **and** conditioning. Use the [source checks](../workflows/minimax-h3/video/finishing.md#what-carries-over) for timing, audio and keyframe requirements.

If a movie repeats a gesture or a syllable at the join, inspect the last second of A and the first new frames of B. Keep the text and seed fixed while comparing 22 and 39 shared frames. Allow more time for B when increasing overlap. Smooth join can ease a small visual discontinuity. It cannot rewrite speech.

## Memory runs out

Start with one job. Lower the canvas budget or requested seconds, check active reference sizes and keep **match** sizing. In photos, try the base path before a 4096 px finish. Try **Manual** in Interactive or **0 Manual** in a Studio graph with pause controls. Check whether a separate writer is still resident. On a fixed movie canvas, choose a shorter extension that exceeds the overlap.

For 06 SeedVR2, try 17 or 13 frames per chunk with three latent frames of overlap. Whole decoded batches still use host RAM. For 07B, shorten the approved interval before previewing all guides. Keep room on disk for a full movie copy per cut and for editable patches.

## A repair changes the performance

Compare against the same numbered source at the same frame. Inspect blinks, lip shapes, the first visible frame after an obstruction and the edge of the mask. Protect uncertain frames or reduce blend and save a new version using the original editable patches. If a close face already reads well, keep the original. A repaired VP9 export has no paired H3 state for another continuation.
