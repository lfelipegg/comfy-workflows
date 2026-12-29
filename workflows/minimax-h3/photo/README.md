# MiniMax H3 · Photo

[Collection](../../../README.md) · [Installation](../../../docs/installation.md) · [Models](../../../docs/models.md) · [Custom nodes](../../../docs/custom-nodes.md) · [Troubleshooting](../../../docs/troubleshooting.md)

Both workflows use the **standalone P-H3 image model** and save a single PNG. The numbers line up with [Krea 2 Photo](../../krea-2/photo/README.md) so you can compare the same tasks across models. Neither needs a previous video, saved take or Director Studio session.

| Starting material | Guide | Open JSON | Saved canvas |
| --- | --- | --- | --- |
| A written scene | [01 · Natural Light](#01) | [01 Natural Light.json](01%20Natural%20Light.json) | 3∶4 · 1760 × 2336 |
| A photo and one change | [03 · Instruction Edit](#03) | [03 Instruction Edit.json](03%20Instruction%20Edit.json) | Source aspect · 4 MP budget |

## Shared setup

1. Install [LFGG](../../../docs/custom-nodes.md) and configure [Prompt Composer](../../../docs/installation.md) even for plain text. Use a ComfyUI build with native `PH3ImageConditioning` and `MiniMaxH3SigmaShift`. The saved graphs also contain native SeedVR2 nodes.
2. Select the [P-H3 weights](../../../docs/models.md) in the three loaders. Use `p-h3-image_int8_convrot.safetensors`, the matching `p-h3-image_text_encoder_int8_convrot.safetensors` in **minimax** mode and `p-h3-image_vae_bf16.safetensors`. Leave the LFGG LoRA rows empty. The file shown in the picker doesn't apply an adapter.
3. Start with **Use LLM** and **Use SeedVR2** off, as saved. Type in **Original user prompt**. The **Final prompt** and **Canvas** previews update after queueing. Both are useful when comparing two versions of a shot.

Keep **video and audio shifts at 1 / 1**. P-H3 uses the same sampling controls as the audiovisual model, with its own settings for stills. **BasicGuider** receives one positive conditioning. **Euler** follows the nine values in **ManualSigmas** from 1 to 0, giving eight sampling intervals. Preserve this list for the first run. The **Generation seed** on RandomNoise is **261225**, fixed. The separate seed in Prompt Composer controls wildcard choices.

<a id="01"></a>

## 01 · Natural Light

[Open workflow](01%20Natural%20Light.json)

Start here for a portrait or environmental photograph from text alone. Give the hands something specific to do and describe how the light reaches the subject. Those details make it easier to judge the result.

1. Write one still moment. For a sign or product label, quote the lettering and identify the surface it belongs on.
2. Set **Canvas** to the desired aspect. Start at **3∶4**, **4 MP**, **32 px** grid. The LFGG node uses 1,048,576 pixels per MP and rounds each dimension down to the grid. At the saved settings, expect **1760 × 2336**. A square at the same budget gives **2048 × 2048**.
3. Keep **Auto** if you enable the writer. Queue with the shared sampler settings. Check the native image at full size before changing the prompt or trying another generation seed.

> A waist-up portrait of a bookbinder at her workbench. Her left thumb holds a strip of linen against the spine of a blue book. Light from a high window on the right catches the threads and falls away across her apron. The shelves behind her are softly out of focus.

**Output** · `output/minimax/H3 Photo/01 Natural Light/PH3_*.png`

Inspect the thumb where it touches the book and the way shadows cross the fabric. Changing the canvas can change framing even with the seed fixed. Once you like the pose, load that exact PNG into [03](#03) for a targeted change. To move straight to motion, use [Animate a Photo](../video/shots.md#01).

<a id="03"></a>

## 03 · Instruction Edit

[Open workflow](03%20Instruction%20Edit.json)

Use this to recolor, remove or replace a detail in one photograph. It accepts your own photo or a PNG from any still workflow. **Picture 1** goes to the vision and text encoder to interpret the instruction and to the VAE for a visual reference. Both paths operate when the optional writer is off.

1. Replace the placeholder in **Source photograph**. Use the original image before finishing if you want to compare edits cleanly. This graph has one picture connected and no mask.
2. Keep **Source aspect** at **4 MP** on a **32 px** grid. This calculates explicit output dimensions from the source ratio. A small photo can yield a larger image. Check the actual size in **Canvas**.
3. In **Original user prompt**, name the change first. Specify the important details to retain. Keep **Preserve** if using the writer. The prefix node adds `Edit <Picture 1>.` to a plain request, so you can omit it. Check for a single prefix in **Final prompt**.
4. Queue with the shared settings. Compare the source and result at the same size, then inspect the edited boundary and at least one untouched region at full resolution.

> Change the blue book cover to forest green. Keep the linen spine, embossed title, hand position, window light and framing unchanged.

**Output** · `output/minimax/H3 Photo/03 Instruction Edit/PH3_*.png`

A successful recolor can still alter facial detail, reflections or small text. For removals, describe what should fill the gap and which shadow belongs to the object. If you want direct control over how strongly the reference holds, try [Krea 2 Instruction Edit](../../krea-2/photo/README.md#03).

<details>
<summary>Optional writing and finishing</summary>

**Writing.** Configure [LFGG Prompt Assistant](../../../docs/installation.md), open **Local LLM**, select a model on your own `llama-server` and turn on **Use LLM**. Each graph has a single writer at temperature **0.25**, seed **264390**. In 01 it expands the brief into a scene. In 03 it also sends the photograph to the configured server, which needs vision support. Creative mode affects this writer only. To reuse the wording, paste **Final prompt** into **Original user prompt** and switch the writer off.

**Finishing.** To save a second version, keep the text, canvas and generation seed fixed, then turn **Use SeedVR2** on and queue again. The [native 7B restoration model and VAE](../../../docs/models.md) process a Lanczos resize at **4096 px** long edge. The group uses tiled encoding and decoding, a single Euler / simple step at seed **42** and wavelet color correction. **Source mix** starts at **0** for full restoration. Increase it to bring back some of the resized P-H3 result if texture looks exaggerated. One run saves only the selected version. If an unavailable loader blocks a base run, keep the switch off and disconnect its `on_true` input in your working copy.

</details>

The PNG can guide a [new H3 video](../video/README.md). For [Continue a Take](../video/finishing.md#05), first render a video and retain its audiovisual state and conditioning. A still PNG contains neither.
