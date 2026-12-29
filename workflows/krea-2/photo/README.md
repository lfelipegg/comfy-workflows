# Krea 2 · Photo

[Collection](../../../README.md) · [Installation](../../../docs/installation.md) · [Models](../../../docs/models.md) · [Custom nodes](../../../docs/custom-nodes.md) · [Troubleshooting](../../../docs/troubleshooting.md)

Start with **01** or **02** to make a picture from words. With a picture you already like, choose **03–05** to change its contents or **06** to work on detail. The saved edits use **one photograph** and no mask. Check the whole frame after an edit.

| Guide | Open JSON | Working canvas | Use LLM | SeedVR2 |
| --- | --- | --- | --- | --- |
| [01 · Portraits and available light](#01) | [Natural Light – Turbo](01%20Natural%20Light%20-%20Turbo.json) | 3∶4 · 1536 × 2048 | Off | **On** |
| [02 · Food, products and materials](#02) | [Still Life – Kroma](02%20Still%20Life%20-%20Kroma.json) | Custom 9∶7 · 1152 × 896 | On | Off |
| [03 · Recolor or change one feature](#03) | [Instruction Edit – Turbo](03%20Instruction%20Edit%20-%20Turbo.json) | Source aspect · up to 1440 px | On | Off |
| [04 · Clear an object and its traces](#04) | [Remove an Object – Turbo](04%20Remove%20an%20Object%20-%20Turbo.json) | Source aspect · up to 1152 px | On | Off |
| [05 · Retry a stubborn change with guidance](#05) | [Guided Edit – RAW](05%20Guided%20Edit%20-%20RAW.json) | Source aspect · up to 1152 px | On | Off |
| [06 · Resample a finished photograph](#06) | [Enlarge and Refine – Turbo](06%20Enlarge%20and%20Refine%20-%20Turbo.json) | Source aspect · up to 1728 px | On | Off |

## Before the first run

All six files use **LFGG**, **RES4LYF** for the second sampler and **ComfyUI-Custom-Scripts** for the final text display. Load the diffusion model named in each guide with `qwen3vl_4b_fp8_scaled.safetensors` in **krea2** mode and `qwen_image_vae.safetensors`. See the [model list](../../../docs/models.md) for filenames and locations.

- **Manual prompting** works in every file. Set **Use LLM** to **off** and type in **Original user prompt**. The selected text goes to both the encoder and **Final prompt**. This skips the writing service. You still need the Qwen3-VL encoder and [LFGG Prompt Composer configuration](../../../docs/installation.md), including a styles CSV and wildcard folder, even for plain text.
- **LoRAs** in the LFGG folder picker apply only when added as enabled rows. Start with this list empty. **03, 04 and 05** also need **comfyui-krea2edit** and the separate **Identity Edit v1.2** model-only LoRA at strength **1.0**. Leave that loader connected.
- **Canvas** comes from the width and height outputs of **LFGG Composition Image by Aspect Ratio**. Leave `divisible_by` at **16**. The composition image output is unused, so changing its palette or seed won't restyle your shot. On **03–06**, replace the placeholder in **Source photograph** and keep **Custom** for the source ratio. A preset can center-crop the picture before any edit. The aligned dimensions can fall below the long-side limit.
- **Sampling** runs twice in every graph. The first KSampler uses **Euler / beta**. Its latent goes through **ClownsharKSampler** for one step at `exponential/res_2s`, `bong_tangent`, denoise **0.20**, CFG **1**, then to the VAE. Turning off SeedVR2 still saves this two-pass result. For comparisons, **fix the second sampler seed** as well as the first. The second defaults to **randomize**. In 01, the main composer, director and six contributing writers also randomize their seeds. Use literal text with the writer off, or fix those seeds too.

<details>
<summary>Using the optional writer</summary>

Configure [Prompt Assistant](../../../docs/installation.md) and select a model served by your own `llama-server` in each assistant inside the purple group. Turn on **Use LLM**. Read **Final prompt** after queueing. To reuse a draft, paste it into **Original user prompt** and switch the writer off. This also keeps the text constant while comparing seeds or settings.

**01 and 02** start in **Auto**. A director plans the scene, six writers contribute details, and a final editor checks the paragraph against the brief. The director requests the `scenario-maker-krea-2` skill. Configure it in LFGG or clear the skill field to use only the embedded instructions. For a tight product brief, try **Preserve**.

**03–06** start in **Preserve**. The first assistant sends the resized picture to your configured server for inspection, so use a vision-capable model and only share pictures appropriate for that server. The second writes the edit or caption. **Balanced**, **Explore**, **Wild** and **Unbound** give the writer increasing latitude where the brief leaves gaps. Creative mode changes the wording, with no direct control over reference strength or denoise.

</details>

<details>
<summary>Saving the base or a SeedVR2 finish</summary>

**Use native SeedVR2** selects the one PNG that **Save selected PNG** writes. For a comparison, save once with the switch off. Keep both sampler seeds and the final wording fixed, switch on, then queue again. **01 opens with restoration on.** If a missing optional model fails validation even with the switch off, disconnect the switch's `on_true` input in your working copy. See [troubleshooting](../../../docs/troubleshooting.md).

The group resizes the decoded result with Lanczos to a **4096 px** long edge, uses the [native SeedVR2 7B model and VAE](../../../docs/models.md), then restores color with **wavelet**. Its separate sampler uses **one Euler / simple step**, seed **42**. Open the group to change **Source mix**. At **0** you see full restoration. At **0.35** the entire result includes 35% of the Lanczos resize. The source here is the decoded Krea picture, even in an edit. **02** starts at **0**, the others at **0.35**. Compare faces, fine lettering and material grain at equal display size before keeping the finish. Restoration can invent texture.

</details>

<a id="01"></a>

## 01 · Natural Light — Turbo

[Open workflow](01%20Natural%20Light%20-%20Turbo.json)

Use **Turbo BF16** for an environmental portrait. Start with words alone. Pick one gesture that will still read at your chosen crop.

1. Leave **Use LLM** off. Describe the person, the gesture, where the light comes from and what the frame includes.
2. Keep **3∶4**, `long_side` **2048** and the first sampler at **8 steps, CFG 1, denoise 1**, fixed seed **314224734028987**. The sampler is saved on **beta** even though the canvas note suggests **simple**. The public copy starts with a neutral portrait brief and an empty optional LoRA list.
3. Queue with SeedVR2 enabled for a **3072 × 4096** portrait, or disable it to inspect the base first. Compare the eyes, hands and fabric against the base before attributing a texture problem to Turbo.

> Waist-up photograph of a ceramicist at a workbench. She rests both hands on the rim of a bowl. A tall window on the right lights her cheek and the folds in her indigo apron. Shelves of drying cups soften behind her.

**Output** · One PNG in `output/Krea 2/Natural Light - Turbo/`. Treat the filename prefix as a label. Read the sampler nodes for the actual recipe. To change just the apron, load the base PNG into [03](#03).

<a id="02"></a>

## 02 · Still Life — Kroma

[Open workflow](02%20Still%20Life%20-%20Kroma.json)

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

[Open workflow](03%20Instruction%20Edit%20-%20Turbo.json)

Use **Turbo BF16 + Identity Edit** for an attribute change with strong reference fidelity.

1. Load the original photograph. Keep **Custom**, long side **1440** and `ref_boost` **4**. Check the target is still visible in the prepared framing.
2. Write one operation and one preservation clause. If using the writer, keep **Preserve**.
3. Start at **8 steps, CFG 1, denoise 1**, first seed **953371**. Queue and compare the subject's face, seams and nearby edges at the same scale as the original.

> Change the blue apron to rust red. Keep its canvas weave, white stitching and brass buckles. Leave the hands, bowl, face and light unchanged.

**Output** · One PNG in `output/Krea 2/Instruction Edit - Turbo/`. If the original color dominates, try reducing `ref_boost` toward **1** with everything else fixed. For outright removal, use [04](#04).

<a id="04"></a>

## 04 · Remove an Object — Turbo

[Open workflow](04%20Remove%20an%20Object%20-%20Turbo.json)

Use **Turbo BF16 + Identity Edit** to clear a prop from a scene. This version drops the reference boost to **1** and asks the writer to account for the space the object occupied.

1. Load the full photograph. Leave enough surrounding surface to establish perspective and texture. Keep **Custom** and long side **1152**.
2. Name the object, its shadow or reflection, the surface to continue and the nearest thing to keep.
3. Queue at **8 steps, CFG 1, denoise 1**, first seed **953371**. Check the empty area for a silhouette, repeated grain and reflected color.

> Remove the spoon and its shadow. Continue the same charcoal slate across the empty area. Keep the salt tin, lettering and light in place.

**Output** · One PNG in `output/Krea 2/Remove an Object - Turbo/`. If the object keeps returning, take the original and the same instruction to [05](#05). Feeding a partially repaired image back in can preserve the defect.

<a id="05"></a>

## 05 · Guided Edit — RAW

[Open workflow](05%20Guided%20Edit%20-%20RAW.json)

Use the **RAW diffusion model + Identity Edit** for a change Turbo resists. RAW here names the model. You can use the same input PNG as in 04. The extra guidance comes from a second image-grounded encoding.

1. Load the original and keep **Custom**, long side **1152**, `ref_boost` **1**. For a comparison, paste the exact instruction used in 04 and turn the writer off.
2. Keep **grounded negative** empty and connected to the same image. At **CFG 3**, this gives the sampler a view of the scene without the requested change to compare against the positive instruction.
3. Queue with **20 steps, denoise 1**, first seed **953371**. Inspect the intended change and then look for shifts in highlights or reflected light elsewhere.

> Remove the glass vase and its reflection from the polished oak ledge. Continue the wood grain to the window. Keep the curtains, window frame and daylight unchanged.

**Output** · One PNG in `output/Krea 2/Guided Edit - RAW/`. More guidance can also change unaffected surfaces. Keep the cleaner of the Turbo and RAW results, then use [06](#06) if you need a larger working image.

<a id="06"></a>

## 06 · Enlarge and Refine — Turbo

[Open workflow](06%20Enlarge%20and%20Refine%20-%20Turbo.json)

Use **Turbo BF16** when the picture is complete and you want a gentle pass over the detail. This graph encodes the resized photograph directly as the starting latent. It skips the Identity Edit adapter and grounded edit nodes.

1. Load the finished photo. Check its long edge against the **1728 px** working limit. Raise the limit if the input is already larger and you want to enlarge it. Keep **Custom** to preserve the framing.
2. Write a caption of the desired image in the present tense. With the writer on, the assistant inspects the resized source and writes that caption.
3. Queue with **5 steps, CFG 1, denoise 0.15**, first seed **524188**. Lower denoise if the first pass changes too much. The one-step ClownsharK pass still follows it. Compare eyelashes, lettering and seams against the original.

> A rust-red canvas apron with white stitching hangs from brass buckles. Soft daylight catches the edge of the pocket and the fine weave along the fold.

**Output** · One PNG in `output/Krea 2/Enlarge and Refine - Turbo/`. Keep the original for exact logos or textures. Try the separate SeedVR2 finish only after checking this pass. To animate a chosen PNG, see [H3 Animate a Photo](../../minimax-h3/video/shots.md#01).
