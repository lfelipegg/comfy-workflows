# Continue, refine and repair H3 footage

[Video catalog](README.md) · [Make a first shot](shots.md) · [Installation](../../../docs/installation.md) · [Models](../../../docs/models.md) · [Custom nodes](../../../docs/custom-nodes.md) · [Troubleshooting](../../../docs/troubleshooting.md)

Start with the files you kept. If you have only a brief or stills, make a [first shot](shots.md) before opening any of these seven workflows.

| What you have | Where to start |
| --- | --- |
| A saved H3 audiovisual (AV) latent and the original stills | [05 manual](#05) for a finished prompt or [05 Studio](#05-studio) for writing and review |
| An existing numbered 05C project | [05C](#05c) to append to a specific movie |
| A compatible MP4, with or without a matching state | [05D](#05d) to start a project and explore different endings |
| A native standalone MP4 or a verified movie ending | [06](#06) to compare a second pass at the same timing |
| A face that loses detail as the camera moves away | [07](#07) for a source with verified AV and conditioning, or [07B](#07b) for an experimental portrait-guided pass |

> [!IMPORTANT]
> **05C through 07B depend on local extensions.** The JSON files define the canvases. The selectors, project storage, face tracking and repair code are separate and aren't bundled here. Check the [dependency list](../../../docs/custom-nodes.md) before installing models. No source takes, states, projects or portraits are supplied.

## What carries over

**A** is the existing take or movie. **B** is the next sampled segment. Three things matter when moving between graphs.

- **MP4** holds the visible picture and soundtrack. A compatible file is enough to rebuild motion in 05D. Re-encoding the last few seconds through the VAEs approximates the original motion.
- **AV latent** stores H3's internal video and audio tensors. **Conditioning** holds the encoded prompt, tags and any reference or guide data. In 05, the CRT loader reads both, but only A's latent is connected to the continuation. B gets fresh wording and pictures. In 06, you can reuse verified conditioning even when the final prompt text is missing.
- **Verified pair** means the loader can check that a saved state belongs to this movie. The numbered movie tools save the latest full sampled segment, its conditioning when available and the complete stereo timeline beside the cumulative MP4. A standalone CRT file in `Takes` has no such movie binding. Matching numbers or renaming it to `Take.safetensors` cannot establish that link.

Paths below start in **`output/minimax/H3 Video/<workflow name>/`**, using the JSON filename without its extension. ComfyUI's media savers use the configured output root. CRT's relative `folder_path` resolves from the **server working directory**. Check where that puts `output/` on your installation, or set the CRT folder explicitly.

**Before queueing Studio**, check every Load Image field. ComfyUI can validate filenames even on inactive branches. Reuse a valid still in unused slots and leave the active count unchanged. For assisted writing, select your local vision-capable model in the writer subgraphs. For **0 Manual**, disable concepts and write the complete prompt yourself. [Review modes and writing setup](shots.md#director-studio) also apply to the continuation graphs.

<details>
<summary>Check a movie before importing it</summary>

Use an original H3 export under ComfyUI's output directory. For 05D, look for one constant **24 fps** H.264 video track, 8-bit 4:2:0 with sRGB transfer, both dimensions divisible by 32 and at least **90 frames**. It needs one synchronized **32 kHz stereo** track. Both tracks start at zero. Gaps in audio timestamps or a duration mismatch over 1,024 samples can fail the check. A file without audio, an HEVC transcode or a 48 fps interpolated version won't work.

06 and the face panels also require AAC audio. The standalone shot, or the saved segment of a movie, must have `17 × n + 5` frames. A cumulative movie needs a verified ending with motion guides and an independent H.264 keyframe at the join. Use the actual paired cut. For face exports, the picture must also use limited-range BT.709 color conversion and PyAV must support lossless VP9 encoding.

</details>

## How much time does a continuation add?

Both 05 graphs, 05C and 05D use **Fix1** with the MiniMax Qwen3-VL encoder, video and audio VAEs, Euler/simple, eight steps, denoise 1, video/audio shifts **12 / 3** and an empty LFGG LoRA stack. They inherit A's dimensions. Leave reference sizing on **match**. The visible LoRA picker applies nothing until you add and enable a row.

Motion Context RAM uses A's last video and audio latents to guide B's opening. Leave `audio_context_length` at **0** to follow the picture. No extra first-frame guide is needed. **Overlap** can be **5, 22, 39 or 56** frames. A must cover it and B must be longer. A longer overlap gives more shared motion and leaves less time for new action.

The graphs round the requested duration up to H3's frame grid. They trim the shared opening from B's picture and sound once, then align stereo to the joined frame count. At **22 frames**, almost **0.92 s** of B is shared. Put a new line of dialogue or an impact after that interval.

| Requested B | Sampled frames | Overlap | New frames | Added time at 24 fps |
| --- | ---: | ---: | ---: | ---: |
| 10 s | 243 | 22 | 221 | 9.208 s |
| 10 s | 243 | 39 | 204 | 8.500 s |
| 15 s | 362 | 22 | 340 | 14.167 s |

For example, two 243-frame takes with 22 shared frames give **464 frames**. Check a second on either side of the join for a repeated gesture, a voice change or a clipped syllable.

<a id="05"></a>

## 05 · Continue a Take

[Open the manual workflow](05%20Continue%20a%20Take.json)

Use this when you have a finished continuation prompt and **three stills**. The original has three wired picture inputs and sends your text straight to H3. It needs the shared Fix1 setup above, CRT, KJNodes, the MiniMax H3 Extender and LFGG's LoRA loader. There is no writing model or review stop.

1. In **Take A**, replace `REPLACE_WITH_TAKE_FOLDER` with the directory containing the desired CRT `.safetensors` file. A Fix1 [02C](shots.md#02c) shot saved with three references is a good starting point. Point the loader at its `Takes/Take 01` folder and leave subfolder crawling off.
2. Set the loader **seed** to the zero-based file index, initially **0**, and keep it fixed. CRT sorts valid states and wraps the index by the number of matches. A changed folder can therefore select a different take. Select **Check the loaded filename** and **Ending** together and use **Queue Selected Output Nodes** for the name and a silent loop of A's last second. A full **Run** also samples B.
3. Load A's three stills in the same order. Replace the sample action in **Direct B**, checking every picture tag. Keep the B seed at **100009**, duration **10 s** and group 05 `context_length` at **22**. Queue **Joined duration** alone for a timing check. It encodes the prompt and pictures.
4. **Run** once. To try another performance, change only **B seed**. Leave the source index alone.

> The courier from `<Picture 1>` keeps walking across the station in `<Picture 2>`. As the train stops, the porter from `<Picture 3>` steps aside. Hold the same wide angle. Brakes hiss, then a suitcase rolls over the tiles.

**Keep both outputs.** `Base/` gets the joined MP4. CRT saves the whole of **B**, including its shared opening and conditioning, in `Takes/Take 01/`. The name includes A's stem, B seed, overlap and B frame count. Leave overwrite off. Feeding B to another 05 makes **B + C**. To keep **A + B + C** in one movie, import the joined MP4 into [05D](#05d).

<a id="05-studio"></a>

## 05 · Director Studio · Continue a Take

[Open the assisted workflow](05%20-%20Director%20Studio%20-%20Continue%20a%20Take.json)

Choose this for **one to four** references, an English or Spanish brief, or a chance to review the wording before sampling. It adds LFGG Prompt Assistant, Comfyroll conversions, Impact Pack's selector and Pixaroma's browser review controls to the [manual 05 setup](#05).

1. Set the same CRT folder and verify the filename and ending as in [05](#05). Here **A file index** drives the loader. It starts at **0**.
2. In **02**, set **Use the first N pictures** to match your sources. It starts at **3**. Update each role and its details. The visual writer also sees three frames from A's final second. With four pictures it fits the writer's copy of Picture 4 to the canvas to batch it with those frames. H3 keeps the original picture. They have no picture numbers and never go into H3's still inputs. Describe any sound that should continue. The writer can't hear A.
3. Replace the **B brief** and **Must preserve / Avoid**. Start at **Direct · Wild · Full**, **10 s**, **22** shared frames and B seed **100009**. For verbatim wording without an LLM, choose **0 Manual**, disable concepts and put all constraints in the brief.
4. Leave **Ideas** on **Pass** and **Final** on **Pause**. Click **Run**, check the timing and edit the draft in group **07**. Click **Continue** there to render. For alternatives, enable three concepts and pause at both reviews. See [Director Studio](shots.md#director-studio) for selecting and editing a concept.

> Keep the lantern from `<Picture 1>` swinging at the same pace. Once it settles, the keeper closes the glass door. Continue the wind under a single metal click. Stay on her hands.

The concept seed **17131**, writer seed **264390** and B seed are independent. Set **Final → Keep** to retain approved text while changing B's seed. Reset to **Pause** before changing A, timing or direction. As in manual 05, the Studio workflow's own `Base/` contains A + B and `Takes/Take 01/` contains B alone. Use [05D](#05d) for a cumulative sequence.

<a id="05c"></a>

## 05C · Director Studio · Extend a Movie

[Open Extend a Movie](05C%20-%20Director%20Studio%20-%20Extend%20a%20Movie.json)

Use this for a **prepared, folder-based project**. It adds the local `h3_movie_cuts.py` loader and saver to the Studio continuation setup. It has no project creation panel. For an ordinary MP4, [05D](#05d) is easier.

<details>
<summary>What a 05C project must contain</summary>

The **project** field names a single directory under `output/minimax/H3 Video/`. The saved value is `05C - Director Studio - Extend a Movie`. In a new project folder, place a copy of your starting MP4 inside `Cut 0000/`. The loader reads a UTF-8 `start.json` in the project root, one level above `Cut 0000`. For a movie named `opening.mp4`, the record has this shape.

```json
{
  "filename": "opening.mp4",
  "sha256": "REPLACE_WITH_THE_LOWERCASE_SHA256_OF_THE_MP4"
}
```

Use the exact filename and the file's 64-character SHA-256 digest. The loader verifies the bytes. Use a compatible 24 fps movie with at least 90 frames. This loader requires the decoded 32 kHz stereo length to equal `round(frames × 32000 / 24)` samples per channel. Unlike 05D, it doesn't adjust a small timing difference. No starting movie or manifest is included.

</details>

1. In **01**, choose `source_cut`. **−1** follows the highest numbered folder, **0** opens the original and a positive number selects that cut. Queue **Check the source** and **Check the actual ending** together to inspect it first. If the newest pair is incomplete, pin an intact number.
2. Supply **1–4** references, initially **3**. Match their order, roles and prompt tags to the selected movie. Replace the example brief and constraints. The saved settings are **Imagine · Wild · Full**, **15 s**, **22** shared frames and video seed **101009**.
3. Keep **Ideas → Pass**, **Final → Pause**. **Run** once, check the source, then review the new action in Final and click **Continue**. Wait for the saved path in **11**. Run one extension at a time.
4. For a new segment, reset Final to **Pause** and follow **−1**. To redo an ending, pin its **parent**. If Cut 0002 came from Cut 0001, select **1**, reuse the approved text and change the video seed. The alternative gets a new number.

> Follow the skater from `<Picture 1>` through the turn already in progress. She glides along the rail in `<Picture 2>`, slows and looks back. Keep the wheel noise continuous, then let it fade.

For **Cut 0000**, H3 encodes the last **90 frames** and **3.75 s** of stereo to recover motion. Later cuts read the saved segment directly. Each `Cut NNNN/` after the original contains the entire `Cut NNNN.mp4` and its matching `Take.safetensors`. Keep them together. To manage several movies, import a completed cut into [05D](#05d) and check its state indicator.

<a id="05d"></a>

## 05D · Director Studio · Movie Studio

[Open Movie Studio](05D%20-%20Director%20Studio%20-%20Movie%20Studio.json)

Use this when you want to choose a movie in the browser, compare endings or branch from an earlier scene. It uses the Studio continuation models and nodes, plus local `h3_movie_studio` and its `h3_movie_cuts.py` helpers. No starting manifest or reference still is required.

1. In **01**, choose **New project…**. Search by folder or filename under ComfyUI output, check the path and use **Play last 3.75 s**. Click **Create project** once to copy the original and any verified adjacent state. To resume, choose an existing project and cut. Browsing and creating a project need no **Run**.
2. Read the indicator. **Verified H3 state** can supply motion directly. **Rebuild motion from MP4** encodes the final 90 frames and 120,000 stereo samples per channel. This also covers ordinary 05 joined exports. A saved segment shorter than the requested overlap falls back to the movie ending.
3. Choose an action below. Changing selections keeps your current edits. **Restore cut settings**, when available, loads the selected cut's recorded direction, pictures, timing, seeds and review text. Check for missing input files, an empty Final box and any LoRAs you enabled separately.
4. Start with **0** pictures, or assign up to four ordered references. Describe the next action. Keep **Imagine · Wild · Full**, **15 s**, **22** shared frames, video seed **101009** and **Smooth join** off for a first comparison.
5. Leave **Ideas → Pass**, **Final → Pause**. **Run**, review the ending and Final, then **Continue**. Wait for **11** to show the saved path before another run. After saving, the panel follows **Latest · Extend movie**. Latest spans all branches.

| Action | If selected Cut 0003 came from 0001 |
| --- | --- |
| **Extend movie** | Keep 0003 and add a new segment. |
| **Reroll segment** | Preview and extend 0001, making a sibling of 0003. Restore 0003's settings, check its Final text, choose **Keep** and change only the video seed to compare performances. Original has no parent to reroll. |
| **Branch here** | Keep 0003 and record an alternate path from there. Change the brief and return Final to **Pause**. |

> The ferry keeps moving left to right. Continue the same slow pan until the lighthouse slips behind the mast. Hold on the wake as a gull calls off camera.

The `Projects/<project>/` directory holds `project.json` and numbered cuts. Each new cut saves the full MP4, `cut.json` and `Take.safetensors`. Allow disk space for every version. Use **Refresh** and reselect a numbered cut if Latest changes during review. Send the preferred cut to [06](#06) for an ending pass or [07](#07) for a single face.

### Smooth join in 05D and 06

Try this OpenCV option for a small brightness flash or position jump in a continuous shot. Leave it off for a deliberate change of light or angle. It eases exposure over up to 24 new frames, can adjust alignment over eight and uses optical flow on the first two. It reserves the last 56 for future motion context. An addition of 51 frames skips smoothing, 68 allows 12 corrected frames and 85 allows 24.

The correction affects the exported picture only. Refining the same ending in 06 decodes the sampled state again. Enable **Smooth join** in 06 if you want the correction on that export too.

<a id="06"></a>

## 06 · Director Studio · Refine a Take

[Open Refine a Take](06%20-%20Director%20Studio%20-%20Refine%20a%20Take.json)

Choose 06 when the action already works. It keeps frame count, frame rate and the original AAC packets. Sampling can still change an expression, a hand contact or lip timing. Start from a short standalone take or a verified movie ending.

**Required setup.** Local `h3_refine` uses both movie modules and `minimax_h3_refinement.py`. The graph includes KJNodes, LFGG, Impact Pack, Pixaroma, native SeedVR2 nodes and the NVIDIA RTX video node. Register the node types for the complete graph. Only the selected method processes the shot. The 3D methods also need the H3 latent upscaler. See [model files](../../../docs/models.md) for the separate branches.

1. In **01**, choose an output MP4 or a numbered Movie Studio cut. Play the segment and click **Use this source**. This resets the method to **Refine**, restores available text, sets new pictures to **0**, disables ideas and sets Final to Pause. Select any other method **after** confirming the source.
2. For a verified take, keep **Saved AV**, **Saved conditioning** if available and **From source**. For an unpaired standalone, choose **Reconstruct MP4**. When sampling a source without conditioning, also select **Review prompt and pictures** and give it a complete prompt. This re-encodes both streams and cannot recover missing guides. Select the original **Fix1** or **FL2VA** family if metadata is missing. A joined 05 movie alone lacks a verified ending. Use a paired movie cut instead.
3. For a first H3 pass, use **0.279 · 1 step**, Euler, shifts **12 / 3**, seed **102009** and LoRAs off. Keep **Smooth join** off. The H3 pass uses the source model family and video VAE. Reconstruction also needs the audio VAE. Fresh text or picture conditioning needs the MiniMax encoder.
4. With **Saved conditioning**, leave Final unchanged even if blank. The embeddings already contain the saved references. To edit, choose **Review prompt and pictures**. **Restore prompt + pictures** loads what it can in order and stops at the first missing image. Check the tags, roles and count. Fix1 takes **0–4** references. FL2VA takes **0–2** endpoints. Verified Fix1 guides and movie motion guides stay attached.
5. Keep **Ideas → Pass**, **Final → Pause**. **Run** once and check the method, dimensions and visible interval. Click **Continue** in group **07** to process the shot. Pressing **Run** again simply returns to review. Compare with the left player in **01** and switch **Saved results** at the same moment.

**Example for fresh conditioning.** Begin with **Manual · Preserve** and put the full description in **03**. The separate instructions box applies only to assisted writing. The visual writer sees the first, middle and last visible frames. Keep any alternative treatments within the same action.

> A potter rotates a blue bowl in both hands. Fine ridges catch the window light through the glaze. Maintain the same grip, turn speed and fixed camera throughout.

### Compare the six methods

| Method | When to use it | Result |
| --- | --- | --- |
| **Refine** | Resample at source size. The only method for a cumulative movie ending. | H3 version |
| **3D upscale only** | Inspect the H3 3D latent upscaler without diffusion sampling. | H3 version |
| **3D upscale + refine** | Run the selected H3 pass on that larger latent. | H3 version |
| **SeedVR2 7B FP16** | Restore texture from decoded frames with the 7B model and SeedVR2 VAE. | Comparison |
| **RTX Ultra** | Try NVIDIA Video Super Resolution on compressed footage. | Comparison |
| **RTX High Bitrate Ultra** | Compare the high-bitrate setting on clean footage. | Comparison |

- **Strength** is the starting noise level and number of updates. Compare **0.279** and **0.444** at one step, then try two steps at **0.444**. Higher starting noise can change more of the performance. Only **Custom schedule** reads group **08**'s simple scheduler, one step and denoise **0.03**. H3 shifts noise levels, so even a small denoise value can change the shot.
- **Upscaling** is standalone only. Start at **1.25×**, with each dimension rounded to a multiple of 32. Compare each method on the same original. SeedVR2 and RTX bypass H3 conditioning, writing and sampling. Both RTX choices require compatible NVIDIA hardware and ignore the seed.
- **SeedVR2 Blend** starts at **75%** restoration and **25%** resized original. Reduce it for shimmering hair or fabric. **0%** saves the resize alone. Group **10** uses 21-frame chunks with three latent frames of overlap, one Euler step and color correction off. Try 17 or 13 frames per chunk for a smaller sampling workload. Whole frame batches still use system RAM.

For movies, **Saved AV** protects the shared opening and audio. Only the last segment's visible frames are replaced. For example, a 362-frame segment with 22 shared frames changes at most the final 340 pictures. Earlier video packets and all AAC packets are copied. Refining an older cut produces a separate version ending there. Later cuts stay in the original project.

**H3 versions** go to `Versions/<source>/Version NNNN/` as `Refined.mp4`, `Take.safetensors` and `refinement.json`. Import the MP4 into a new [05D](#05d) project and check for verified state. **3D upscale only** on an unpaired MP4 can create usable AV without conditioning. That supports motion in 05D but cannot supply a native 07 repair. **Comparisons** go to `Comparisons/<source>/Version NNNN/` as `Compared.mp4` and `comparison.json`. They have no corresponding H3 state. Keep the original pair.

<a id="07"></a>

## 07 · Director Studio · Repair a Face

[Open Repair a Face](07%20-%20Director%20Studio%20-%20Repair%20a%20Face.json)

Use this for one person in a continuous shot. A close face may already have better detail than the repair can produce. The single node is intentional. Its custom panel handles tracking, approval, sampling and comparison. **Use the panel buttons.** The main Run button starts no repair.

**Required setup.** Local `h3_face_repair` uses the 06 source helpers, H3 FaceRefine's `H3FaceTrackCrop`, Ultralytics and the detector folders registered by Impact Subpack. It scans with `face_yolov8m.pt` and, for Auto hand protection, `PitHandDetailer-v1b-seg.pt`. Native repair requires **verified AV and saved conditioning**, the Fix1 model and H3 video VAE. A compatible standalone MP4 alone supports tracking.

1. Search the output library for the original source, inspect the state indicator and click **Use this source**. Choose **First** and **Last** as zero-based, inclusive frames. The initial range spans up to **124 frames**. For movie repair, stay inside the visible part of the last saved segment. Begin on a clear view because the first crop guides H3.
2. Start with **35%** face confidence and **Hand protection → Auto**. Click **Find faces**, pause on a clear frame, select one box or thumbnail and click **Track this face**. Lower confidence can reveal faint faces and false positives.
3. Watch **Paste mask** through the entire range. Green shows the repair area, blue marks hand exclusions and amber keeps the original. Check the edges near hair, profiles and hands. After a gap, use **Confirm same person** only if you recognize them. To protect a range, click **Keep original from here**, move to its last frame and choose **Through this frame**.
4. Click **Approve track** once the mask follows the intended person. Approval records the track. Changing the interval or confidence resets tracking. Changes to protections require another review.
5. Open **Repair & compare → New repair**. Choose a blend explicitly, keep seed **102009** and leave **Keep editable repair** on. Click **Repair face** and confirm the source and range. The panel applies one Euler step at **0.279** to moving **896 × 896** crops with shifts **12 / 3** and locked audio.
6. Compare at **Range start**, then step through the first and last repaired frames and any obstructions. Check eyes and speech at **Native face**. Select an editable result, change the blend and click **Save new blend** to remix without another H3 pass.

**Blend choice.** **Auto** uses a nine-frame average of face height within each uninterrupted section. At **130 px** or more it retains the original, at **100 px** or less it uses the full repair, and between them it fades. **Manual** sets one amount for usable frames. Even at **100%** the edges feather. Hand protection is separate. Auto can keep an entire major crossing original. Inspect the mask before using **Exclude hand only** to recover the visible part.

**Example source direction.** “The mechanic looks up and smiles as the camera slowly pulls away.” This belongs in the original shot. 07 reuses saved conditioning and has no new prompt field. Watch whether the smile changes as the face gets smaller.

Each result goes to `Versions/<source>/Version NNNN/` as `Repaired.mp4` and `repair.json`. To reopen, select the original source and open **Repair & compare**. Keep the first editable version's `editable/patches.safetensors`. Later blends reuse it. Turning editable storage off limits new blends to the current server session.

<a id="07b"></a>

## 07B · Director Studio · LTX Face Repair

[Open LTX Face Repair](07B%20-%20Director%20Studio%20-%20LTX%20Face%20Repair.json)

Try this experimental alternative when you have a clear portrait of the same person. A compatible standalone MP4 can work **without saved H3 AV**. It uses 07's tracking stack plus local `h3_ltx_face`, the P-H3 Image editor, distilled KOVA LTX 2.5, Gemma 4 and compatible video and audio VAEs. Check the [exact model names](../../../docs/models.md). The right panel checks for missing and duplicate files.

1. In the left panel, follow [07's tracking steps](#07) through **Approve track**. Stop there. **Repair face** on the left starts the native H3 method. Keep a single tracking panel on the canvas.
2. Replace `example.png` with a clear portrait of the selected person. Click **Check** on the right to verify files and inspect Auto coverage. This step does no sampling.
3. Start with seed **102009** and **Preview one guide**. This runs a P-H3 image edit. Compare the source and guide for face position, scale, gaze, blink and mouth shape. Reject a displaced or enlarged face early. **Preview all guides** runs an edit for each guide.
4. Keep **Manual 100%** for a first direct comparison or choose the same Auto blend as 07. **Repair with LTX** regenerates the guides and processes the selected interval in one window. Start short. Longer intervals need more memory.
5. Unmute the comparison and check whether the mouth movements still match the original speech. Try **Save new blend** without resampling. Reopen by selecting the original, clicking **Check** and choosing the edition in **View**.

**Example source direction.** “The conductor lowers her baton, blinks and quietly counts in the players.” The node uses fixed directions, so there is no new prompt to enter. Use a portrait for identity and check that the guide preserves the crop's blink and mouth position.

P-H3 edits at **2048 × 2048** roughly every 16 frames, resumes after a protected gap and includes the final usable frame. LTX receives **512 × 512** crops and aligned audio. Its fixed pass uses source strength **0.30**, guide strength **0.50** and three Euler ancestral steps. Check blinks and consonants closely. A recognizable face can still give a different performance.

07B writes its own `Versions/<source>/Version NNNN/` with `Repaired.mp4`, `repair.json` and editable patches on the first pass. Retain the version that owns the patches.

> [!NOTE]
> **Both face workflows are finishing steps.** Their lossless VP9 MP4s keep the source AAC and have no matching full-frame H3 state. For more footage, go back to the paired original in [05D](#05d). Keep repairs separate from the project's numbered cuts.
