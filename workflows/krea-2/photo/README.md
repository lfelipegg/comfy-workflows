# Krea 2 · Photo

[Collection](../../../README.md) · [Installation](../../../docs/installation.md) · [Models](../../../docs/models.md) · [Custom nodes](../../../docs/custom-nodes.md) · [Troubleshooting](../../../docs/troubleshooting.md)

Start with **01** or **02** to make a picture from words. With a picture you already like, choose **03–05** to change its contents or **06** to work on detail. The saved edits use **one photograph** and no mask. Check the whole frame after an edit.

Choose an **original** to render directly, [**Director Studio**](#director-studio) to review a prompt during a run, or [**Interactive Director Studio**](#interactive-director-studio) to develop and approve it before queuing. All three editions share the canvas, sampler settings and SeedVR2 defaults below. The **Use LLM** switch and output folders in the numbered guides refer to the originals.

| Guide | Original JSON | Director Studio JSON | Interactive JSON | Working canvas | SeedVR2 |
| --- | --- | --- | --- | --- | --- |
| [01 · Portraits and available light](#01) | [Natural Light – Turbo](01%20Natural%20Light%20-%20Turbo.json) | [01 Studio](01%20-%20Director%20Studio%20-%20Natural%20Light%20-%20Turbo.json) | [01 Interactive](01%20-%20Interactive%20Director%20Studio%20-%20Natural%20Light%20-%20Turbo.json) | 3∶4 · 1536 × 2048 | **On** |
| [02 · Food, products and materials](#02) | [Still Life – Kroma](02%20Still%20Life%20-%20Kroma.json) | [02 Studio](02%20-%20Director%20Studio%20-%20Still%20Life%20-%20Kroma.json) | [02 Interactive](02%20-%20Interactive%20Director%20Studio%20-%20Still%20Life%20-%20Kroma.json) | Custom 9∶7 · 1152 × 896 | Off |
| [03 · Recolor or change one feature](#03) | [Instruction Edit – Turbo](03%20Instruction%20Edit%20-%20Turbo.json) | [03 Studio](03%20-%20Director%20Studio%20-%20Instruction%20Edit%20-%20Turbo.json) | [03 Interactive](03%20-%20Interactive%20Director%20Studio%20-%20Instruction%20Edit%20-%20Turbo.json) | Source aspect · up to 1440 px | Off |
| [04 · Clear an object and its traces](#04) | [Remove an Object – Turbo](04%20Remove%20an%20Object%20-%20Turbo.json) | [04 Studio](04%20-%20Director%20Studio%20-%20Remove%20an%20Object%20-%20Turbo.json) | [04 Interactive](04%20-%20Interactive%20Director%20Studio%20-%20Remove%20an%20Object%20-%20Turbo.json) | Source aspect · up to 1152 px | Off |
| [05 · Retry a stubborn change with guidance](#05) | [Guided Edit – RAW](05%20Guided%20Edit%20-%20RAW.json) | [05 Studio](05%20-%20Director%20Studio%20-%20Guided%20Edit%20-%20RAW.json) | [05 Interactive](05%20-%20Interactive%20Director%20Studio%20-%20Guided%20Edit%20-%20RAW.json) | Source aspect · up to 1152 px | Off |
| [06 · Resample a finished photograph](#06) | [Enlarge and Refine – Turbo](06%20Enlarge%20and%20Refine%20-%20Turbo.json) | [06 Studio](06%20-%20Director%20Studio%20-%20Enlarge%20and%20Refine%20-%20Turbo.json) | [06 Interactive](06%20-%20Interactive%20Director%20Studio%20-%20Enlarge%20and%20Refine%20-%20Turbo.json) | Source aspect · up to 1728 px | Off |

## Before the first run

All 18 files use **LFGG** and **RES4LYF**. Originals also need **ComfyUI-Custom-Scripts** for the final text display. Director Studio uses **Impact Pack** for concept selection and **Pixaroma** for browser review. Interactive uses the [LFGG Director Studio node](../../../docs/custom-nodes.md#lfgg) for both. See the [dependency table](../../../docs/custom-nodes.md) for each edition.

Load the diffusion model named in each guide with `qwen3vl_4b_fp8_scaled.safetensors` in **krea2** mode and `qwen_image_vae.safetensors`. See the [model list](../../../docs/models.md) for filenames and locations.

- **Manual prompting** works in every file. In an original, turn **Use LLM** off and type in **Original user prompt**. The selected text goes to both the encoder and **Final prompt**. In Director Studio, select **0 Manual** and put all instructions in the main prompt. [Configure Prompt Composer](../../../docs/installation.md#configure-lfgg) for these two editions. In Interactive, use **Manual** and **Literal** for plain text without a writer or libraries.
- **LoRAs** in the LFGG folder picker apply only when added as enabled rows. Start with this list empty. **03, 04 and 05** also need **comfyui-krea2edit** and the separate **Identity Edit v1.2** model-only LoRA at strength **1.0**. Leave that loader connected.
- **Canvas** comes from **LFGG Composition Image by Aspect Ratio** in originals and **LFGG Dimensions by Aspect Ratio** in both Studio editions. Leave `divisible_by` at **16**. Originals use only the dimensions, so changing the composition palette or seed won't restyle your shot. On **03–06**, replace **Source photograph** with your own image and keep **Custom** for the source ratio. A preset can center-crop the picture before any edit. The aligned dimensions can fall below the long-side limit.
- **Sampling** runs twice in every graph. The first KSampler uses **Euler / beta**. Its latent goes through **ClownsharKSampler** for one step at `exponential/res_2s`, `bong_tangent`, denoise **0.20**, CFG **1**, then to the VAE. Turning off SeedVR2 still saves this two-pass result. For comparisons, **fix the second sampler seed** as well as the first. The second defaults to **randomize**. In original 01, the main composer, director and six contributing writers also randomize their seeds. Use literal text with the writer off, or fix those seeds too.

<details>
<summary>Using the optional writer in the originals</summary>

**Use LLM** starts off in 01 and on in 02–06. Configure [Prompt Assistant](../../../docs/installation.md#optional-writing-assistant) and select a model served by your own `llama-server` in each assistant inside the purple group. Turn on **Use LLM**. Read **Final prompt** after queueing. To reuse a draft, paste it into **Original user prompt** and switch the writer off. This also keeps the text constant while comparing seeds or settings.

**01 and 02** start in **Auto**. A director plans the scene, six writers contribute details, and a final editor checks the paragraph against the brief. The director requests the `scenario-maker-krea-2` skill. Configure it in LFGG or clear the skill field to use only the embedded instructions. For a tight product brief, try **Preserve**.

**03–06** start in **Preserve**. The first assistant sends the resized picture to your configured server for inspection, so use a vision-capable model and only share pictures appropriate for that server. The second writes the edit or caption. **Balanced**, **Explore**, **Wild** and **Unbound** give the writer increasing latitude where the brief leaves gaps. Creative mode changes the wording, with no direct control over reference strength or denoise.

</details>

<details>
<summary>Saving the base or a SeedVR2 finish</summary>

**Use native SeedVR2** in originals or **Use SeedVR2** in either Studio edition selects which image to save as a single PNG. For a comparison, save once with the switch off. Keep both sampler seeds and the final wording fixed, switch on, then queue again. **01 opens with restoration on.** If a missing optional model fails validation even with the switch off, disconnect the switch's `on_true` input in your working copy. See [troubleshooting](../../../docs/troubleshooting.md).

The group resizes the decoded result with Lanczos to a **4096 px** long edge, uses the [native SeedVR2 7B model and VAE](../../../docs/models.md), then restores color with **wavelet**. Its separate sampler uses **one Euler / simple step**, seed **42**. Open the group to change **Source mix**. At **0** you see full restoration. At **0.35** the entire result includes 35% of the Lanczos resize. The source here is the decoded Krea picture, even in an edit. **02** starts at **0**, the others at **0.35**. Compare faces, fine lettering and material grain at equal display size before keeping the finish. Restoration can invent texture.

</details>

## Interactive Director Studio

These six files use **Open Studio** at node **502**. The applied prompt starts blank. For a first run without a writing server, try the example under [01](#01).

1. On **01–02**, enter an English brief. On **03–06**, first choose your photograph at **11**. In Studio, choose **Review source**, check the crop and describe the intended change and protected details. Review the source again after replacing it or changing the crop.
2. For your own wording, set **Assistance → Manual**, enable **Template and wildcards → Literal** and choose **Review prompt**. For [assisted writing](../../../docs/installation.md#optional-writing-assistant), use **Director** to review choices by stage or **Single pass** to draft once.
3. Check the exact wording and click **Apply**. This saves the prompt to the graph. Save a working copy, then press **Run** when ready. The applied prompt works with the writer offline. The PNG goes to the same output folder as the matching Director Studio edition.

**Compare options…** shows the image count, sampler steps, enlargement and any matching local timings. **Queue previews** starts image jobs. Review results in **Gallery**. On 04, **Compare source and result → Select edit area** can save a separate working-size composite with your grayscale mask.

**References → Use as primary source** saves the current draft and opens a new 03–06 edit in a separate tab. This uses the full picture as the sole source at 11. To enable the switch, [install the named templates](../../../docs/installation.md#interactive-templates). 01 and 02 still take text only.

Drafts and retained pictures stay in local Studio storage. Export a `.lfggstudio` project to carry them to another installation. A workflow JSON carries the applied wording and may refer to a locally stored picture.

## Director Studio

All six Studio files open at **3 Direct · Full** with concepts off. **01–02** use **Balanced** for a new scene. **03–05** use **Preserve** and a very short edit instruction. **06** uses **Preserve** and a caption of the finished photo.

1. **Choose a writer or go manual.** For assisted writing, replace the saved local model ID in the **Concept writer** and **Plan, draft and final writer** groups with a model on [your server](../../../docs/installation.md#optional-writing-assistant). On 03–06, the writer can send the working crop to that server. Choose a vision-capable model or use **0 Manual** to skip the writer.
2. **Write the brief** in English or Spanish in **Original prompt** or **Original instruction**. For assisted writing, use **Must preserve / Avoid** and **Exact lettering** for constraints. Open the framing group to direct viewpoint, light and focus. In Manual, include those details in the main text.
3. **Review in the ComfyUI browser.** Leave **Ideas** on **Pass** and **Final** on **Pause**. Press **Run**, check the working crop on 03–06 and edit the text in **Final**. Press **Continue** there to render. Studio saves one PNG under `output/Krea 2/` in a folder named after the workflow, for example `02 - Director Studio - Still Life - Kroma/`.

To try alternatives, enable **Generate three concepts** with assistance on and set **Ideas** to **Pause**. Run, review the lines marked `#A`, `#B` and `#C`, choose the letter in **Develop this concept** and press **Continue**. Review **Final** as usual.

To reuse approved wording, set **Final** to **Keep**. Return it to **Pause** when you change the brief. For a direct render, turn concepts off and set both boxes to **Pass**.

<a id="01"></a>

## 01 · Natural Light — Turbo

[Original JSON](01%20Natural%20Light%20-%20Turbo.json) · [Director Studio JSON](01%20-%20Director%20Studio%20-%20Natural%20Light%20-%20Turbo.json) · [Interactive JSON](01%20-%20Interactive%20Director%20Studio%20-%20Natural%20Light%20-%20Turbo.json)

Use **Turbo BF16** for an environmental portrait. Start with words alone. Pick one gesture that will still read at your chosen crop.

1. Leave **Use LLM** off in the original. Describe the person, the gesture, where the light comes from and what the frame includes.
2. Keep **3∶4**, `long_side` **2048** and the first sampler at **8 steps, CFG 1, denoise 1**, fixed seed **314224734028987**. The sampler is saved on **beta** even though the original's canvas note suggests **simple**. The original and Director Studio start with a neutral portrait brief. Interactive starts with a blank prompt. All three have an empty optional LoRA list.
3. Queue with SeedVR2 enabled for a **3072 × 4096** portrait, or disable it to inspect the base first. Compare the eyes, hands and fabric against the base before attributing a texture problem to Turbo.

> Waist-up photograph of a ceramicist at a workbench. She rests both hands on the rim of a bowl. A tall window on the right lights her cheek and the folds in her indigo apron. Shelves of drying cups soften behind her.

**Output** · One PNG in `output/Krea 2/Natural Light - Turbo/`. Treat the filename prefix as a label. Read the sampler nodes for the actual recipe. To change just the apron, load the base PNG into [03](#03).

<a id="02"></a>

## 02 · Still Life — Kroma

[Original JSON](02%20Still%20Life%20-%20Kroma.json) · [Director Studio JSON](02%20-%20Director%20Studio%20-%20Still%20Life%20-%20Kroma.json) · [Interactive JSON](02%20-%20Interactive%20Director%20Studio%20-%20Still%20Life%20-%20Kroma.json)

Use **Kroma v0.3.1 Turbo OPD** for a tabletop or product scene from text. The writer separates materials and lettering from placement, surface contact and reflections. Use this when the position of a handle or the finish on a surface matters.

1. Put the count and positions in the brief. Put exact lettering in double quotes and say which object carries it.
2. Keep **Custom** at **9∶7**, long side **1152**. Leave the writer on for a short brief, or switch it off to send finished prose.
3. Start at **8 steps, CFG 1, denoise 1**, first seed **528799**. Queue with SeedVR2 off and inspect letters, overlapping edges and contact shadows at full size.

> A white enamel tin marked "SALT" in black sits on the left of a slate board. A wooden spoon rests against its right side, handle toward the camera. Light from a high window draws one narrow highlight along the rim.

**Output** · One PNG in `output/Krea 2/Still Life - Kroma/`. Quoting text helps preserve the request through the writer. Verify the rendered spelling separately. Try [04](#04) to take a prop out of a good composition.

## How the three instruction editors read the photo

**03–05** start sampling from an empty target. They use the prepared photograph twice. **Krea2EditGroundedEncode** lets the encoder locate the subject of the instruction, with `grounding_px` **768**. **Krea2EditModelPatch** uses the photo and VAE to carry appearance into the diffusion model, with `fit_mode` **fit**. Keep both paths connected even when writing manually.

`ref_boost` pulls the result toward the reference's appearance above **1**. At **1** the normal reference path still runs. This makes a useful distinction between preserving a jacket's seams during a recolor and letting a whole object disappear. The second control, `ref_boost_a`, has no effect with one reference.

<a id="03"></a>

## 03 · Instruction Edit — Turbo

[Original JSON](03%20Instruction%20Edit%20-%20Turbo.json) · [Director Studio JSON](03%20-%20Director%20Studio%20-%20Instruction%20Edit%20-%20Turbo.json) · [Interactive JSON](03%20-%20Interactive%20Director%20Studio%20-%20Instruction%20Edit%20-%20Turbo.json)

Use **Turbo BF16 + Identity Edit** for an attribute change with strong reference fidelity.

1. Load the original photograph. Keep **Custom**, long side **1440** and `ref_boost` **4**. Check the target is still visible in the prepared framing.
2. Write one operation and one preservation clause. If using the writer, keep **Preserve**.
3. Start at **8 steps, CFG 1, denoise 1**, first seed **953371**. Queue and compare the subject's face, seams and nearby edges at the same scale as the original.

> Change the blue apron to rust red. Keep its canvas weave, white stitching and brass buckles. Leave the hands, bowl, face and light unchanged.

**Output** · One PNG in `output/Krea 2/Instruction Edit - Turbo/`. If the original color dominates, try reducing `ref_boost` toward **1** with everything else fixed. For outright removal, use [04](#04).

<a id="04"></a>

## 04 · Remove an Object — Turbo

[Original JSON](04%20Remove%20an%20Object%20-%20Turbo.json) · [Director Studio JSON](04%20-%20Director%20Studio%20-%20Remove%20an%20Object%20-%20Turbo.json) · [Interactive JSON](04%20-%20Interactive%20Director%20Studio%20-%20Remove%20an%20Object%20-%20Turbo.json)

Use **Turbo BF16 + Identity Edit** to clear a prop from a scene. This version drops the reference boost to **1** and asks the writer to account for the space the object occupied.

1. Load the full photograph. Leave enough surrounding surface to establish perspective and texture. Keep **Custom** and long side **1152**.
2. Name the object, its shadow or reflection, the surface to continue and the nearest thing to keep.
3. Queue at **8 steps, CFG 1, denoise 1**, first seed **953371**. Check the empty area for a silhouette, repeated grain and reflected color.

> Remove the spoon and its shadow. Continue the same charcoal slate across the empty area. Keep the salt tin, lettering and light in place.

**Output** · One PNG in `output/Krea 2/Remove an Object - Turbo/`. If the object keeps returning, take the original and the same instruction to [05](#05). Feeding a partially repaired image back in can preserve the defect.

<a id="05"></a>

## 05 · Guided Edit — RAW

[Original JSON](05%20Guided%20Edit%20-%20RAW.json) · [Director Studio JSON](05%20-%20Director%20Studio%20-%20Guided%20Edit%20-%20RAW.json) · [Interactive JSON](05%20-%20Interactive%20Director%20Studio%20-%20Guided%20Edit%20-%20RAW.json)

Use the **RAW diffusion model + Identity Edit** for a change Turbo resists. RAW here names the model. You can use the same input PNG as in 04. The extra guidance comes from a second image-grounded encoding.

1. Load the original and keep **Custom**, long side **1152**, `ref_boost` **1**. For a comparison, paste the exact instruction used in 04 and turn the writer off.
2. Keep **grounded negative** empty and connected to the same image. At **CFG 3**, this gives the sampler a view of the scene without the requested change to compare against the positive instruction.
3. Queue with **20 steps, denoise 1**, first seed **953371**. Inspect the intended change and then look for shifts in highlights or reflected light elsewhere.

> Remove the glass vase and its reflection from the polished oak ledge. Continue the wood grain to the window. Keep the curtains, window frame and daylight unchanged.

**Output** · One PNG in `output/Krea 2/Guided Edit - RAW/`. More guidance can also change unaffected surfaces. Keep the cleaner of the Turbo and RAW results, then use [06](#06) if you need a larger working image.

<a id="06"></a>

## 06 · Enlarge and Refine — Turbo

[Original JSON](06%20Enlarge%20and%20Refine%20-%20Turbo.json) · [Director Studio JSON](06%20-%20Director%20Studio%20-%20Enlarge%20and%20Refine%20-%20Turbo.json) · [Interactive JSON](06%20-%20Interactive%20Director%20Studio%20-%20Enlarge%20and%20Refine%20-%20Turbo.json)

Use **Turbo BF16** when the picture is complete and you want a gentle pass over the detail. This graph encodes the resized photograph directly as the starting latent. It skips the Identity Edit adapter and grounded edit nodes.

1. Load the finished photo. Check its long edge against the **1728 px** working limit. Raise the limit if the input is already larger and you want to enlarge it. Keep **Custom** to preserve the framing.
2. Write a caption of the desired image in the present tense. With the writer on, the assistant inspects the resized source and writes that caption.
3. Queue with **5 steps, CFG 1, denoise 0.15**, first seed **524188**. Lower denoise if the first pass changes too much. The one-step ClownsharK pass still follows it. Compare eyelashes, lettering and seams against the original.

> A rust-red canvas apron with white stitching hangs from brass buckles. Soft daylight catches the edge of the pocket and the fine weave along the fold.

**Output** · One PNG in `output/Krea 2/Enlarge and Refine - Turbo/`. Keep the original for exact logos or textures. Try the separate SeedVR2 finish only after checking this pass. To animate a chosen PNG, see [H3 Animate a Photo](../../minimax-h3/video/shots.md#01).
