# Custom nodes by workflow

[Collection](../README.md) · [Installation](installation.md) · [Models](models.md) · [Troubleshooting](troubleshooting.md)

Choose **one row** to start. This inventory includes nodes inside subgraphs, including the optional writer and finish paths. A switch can skip work at execution time while ComfyUI still needs the node class to load and validate the graph.

| Workflow | Public packs for the saved graph | Local dependency |
| --- | --- | --- |
| Krea originals 01–06 | LFGG, RES4LYF, Custom Scripts. Add Krea2Edit for 03–05. | None |
| Krea Studio 01–06 | LFGG, RES4LYF, Impact Pack, Pixaroma. Add Krea2Edit for 03–05. | None |
| Krea Interactive 01–06 | [LFGG with Director Studio](#lfgg), RES4LYF. Add Krea2Edit for 03–05. | None |
| Both H3 photos | LFGG | None |
| Original video 01, 02, 02B, 03, 03B, 04 | LFGG, KJNodes, CRT | None |
| Video Studio 01, 02B, 02C, 03, 03B, 04 | LFGG, KJNodes, CRT, Impact Pack, Pixaroma | None |
| Original video 05 | LFGG, KJNodes, CRT, MiniMax H3 Extender | None |
| Video Studio 05 | Original 05 packs plus Comfyroll, Impact Pack, Pixaroma | None |
| 05C and 05D | Studio 05 packs, including CRT for state storage | [Movie modules](#local-extensions) |
| Video 06 | LFGG, KJNodes, Impact Pack, Pixaroma, NVIDIA VFX, CRT for state storage | [Refinement and movie modules](#local-extensions) |
| 07 and 07B | H3 FaceRefine, Impact Subpack with its Impact Pack setup, CRT for paired states | [Tracking, repair and source modules](#local-extensions) |

## Public repositories

### LFGG

[comfyui-lfgg-nodes](https://github.com/lfelipegg/comfyui-lfgg-nodes) is the author's public pack. Use the frontend extension bundled with it. The [configuration guide](installation.md#configure-lfgg) covers both manual and assisted writing.

For **Krea Interactive 01–06**, use a build with `LFGG_DirectorStudio` and the matching browser extension. The reference build is [LFGG Nodes commit `00f404f`](https://github.com/lfelipegg/comfyui-lfgg-nodes/commit/00f404fb45a31d36d4efd5c808de5252be4941ff). Confirm that **Open Studio** appears at node **502**. The Interactive graphs use LFGG's own editor and need neither Impact Pack nor Pixaroma.

| Node ID | Role |
| --- | --- |
| `LFGG_CompositionImageByAspectRatio` | Krea originals use its size outputs for the working canvas. |
| `LFGG_DirectorStudio` | Krea Interactive editor, source review, Gallery and approved prompt output. |
| `LFGG_DimensionsByAspectRatio` | Both Krea Studio editions get working dimensions from the ratio and long edge. |
| `LFGG_DimensionsByRatioAndMegapixels`, `LFGG_ImageDimensionsByMegapixels` | H3 canvas from a chosen ratio or a picture. |
| `LFGG_PowerLoraLoaderFolder` | Ordered adapters. The picker selects a candidate. Enabled rows apply it. |
| `LFGG_PromptComposer` | Text, styles and wildcards in Krea originals, Krea Studio, both H3 photos and six original video starters. |
| `LFGG_PromptAssistant` | Calls a separately configured writing server. |
| `LFGG_StringJoin` | Assembles Krea writing instructions and contributions in socket order. |

### Third-party packs

| Maintainer and repository | Graph IDs and purpose |
| --- | --- |
| [ClownsharkBatwing · RES4LYF](https://github.com/ClownsharkBatwing/RES4LYF) | `ClownsharKSampler_Beta` runs after the primary Krea sampler, including when restoration is off. |
| [pythongosssss · Custom Scripts](https://github.com/pythongosssss/ComfyUI-Custom-Scripts) | `ShowText\|pysssss` displays the selected prompt in Krea originals. |
| [lbouaraba · Krea2Edit](https://github.com/lbouaraba/comfyui-krea2edit) | `Krea2EditGroundedEncode`, `Krea2EditModelPatch` for the image-aware editors. Use a build with the fit mode and reference boost controls. |
| [kijai · KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | `MiniMaxH3TokenCounter` throughout 01–06, `ImageResizeKJv2` in 01, `PreviewAnimation` for continuation and `GetImagesFromBatchIndexed` for Studio continuation cues. |
| [PGCRT · CRT-Nodes](https://github.com/PGCRT/CRT-Nodes) | `SaveLatentsConditioning` and `LoadLatentsConditioning`. The installed 2.21.0 pack uses the v2 codec with nested video and audio tensors. Movie and refinement helpers also import this codec directly. |
| [tritant · MiniMax H3 Extender](https://github.com/tritant/ComfyUI_MiniMax_H3_Extender) | `MiniMaxH3MotionContextRAM` supplies motion and audio context in both 05 files, 05C and 05D. |
| [ltdrdata · Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) | `ImpactStringSelector` picks writing instructions and concepts. |
| [Pixaroma · ComfyUI-Pixaroma](https://gitlab.com/pixaroma/comfyui-pixaroma) | `PixaromaPauseText` and its browser extension implement the Ideas and Final review stops. |
| [Suzie1 · Comfyroll](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) | `CR String To Combo`, `CR String To Number` convert overlap choices in Studio 05, 05C and 05D. |
| [Comfy-Org · NVIDIA VFX](https://github.com/Comfy-Org/ComfyUI_Nvidia_VFX_Nodes) | `RTXVideoSuperResolution` in 06. Formerly NVIDIA RTX Nodes. Its RTX methods require supported NVIDIA hardware and the pack's CUDA and Python dependencies. |
| [Carasibana · H3 FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) | 07 and 07B call the registered `H3FaceTrackCrop` implementation internally. Installing it alone won't create either review panel. |
| [ltdrdata · Impact Subpack](https://github.com/ltdrdata/ComfyUI-Impact-Subpack) | Registers the Ultralytics detector folders used by the panels. See [detector weights](models.md#face-repair). |

## Local extensions

**Five workflows cannot run from the public packs alone.** The following modules were present in the development installation. No public distribution of these implementations was verified. They include backend file handling and browser controls that a JSON import cannot supply.

| File | Missing module and nodes | Other requirements |
| --- | --- | --- |
| 05C | `h3_movie_cuts.py` — `LoadH3MovieCut`, `SaveH3MovieCut` | A [prepared project](../workflows/minimax-h3/video/finishing.md#05c) and CRT's `crt_nodes.py._latent_conditioning_codec`. |
| 05D | `h3_movie_studio` — `LoadH3StudioCut`, `H3StudioJoin`, `SaveH3StudioCut` | 05C module, library and project routes, web controls and PyAV. Its file browser uses Python 3.12's `Path.is_junction()`. Smooth join uses OpenCV. |
| 06 | `h3_refine` — `LoadH3RefineTake`, `PrepareH3RefineTake`, `DecodeH3Comparison`, `SaveH3RefineTake` | Both movie modules and `minimax_h3_refinement.py`. This separate helper supplies `MiniMaxH3MatchGuideResolution` inside the implementation. |
| 07 | `h3_face_repair` — `H3ReviewFaceTrack` | Imports the 06 source and export helpers and their dependencies. Needs CPU Ultralytics detection, OpenCV, tracking helpers and PyAV with lossless VP9 encoding. |
| 07B | `h3_ltx_face` — `H3LTXFaceRepair` | Uses the 07 tracking panel, the entire source chain above, native P-H3 and LTX operations, and the [07B model set](models.md#face-repair). |

An import of another module's Python helpers doesn't load its entire canvas. For example, 07 needs the 06 source code but never runs its RTX comparison branch.

<details>
<summary>Full native inventory and audit scope</summary>

Across 39 files there are 113 subgraph definitions and 100 distinct node types after resolving subgraph instances. The breakdown is 63 native backend types, the frontend's `MarkdownNote`, nine LFGG types, 16 other public custom types and 11 local types. Helpers called from Python aren't counted as graph nodes. All saved nodes use normal mode. Inactive paths here are controlled by switches, review gates, lazy inputs and empty adapter lists.

| Native group | Node IDs |
| --- | --- |
| Loading and sampling | `UNETLoader`, `CLIPLoader`, `VAELoader`, `LoraLoaderModelOnly`, `LatentUpscaleModelLoader`, `CLIPTextEncode`, `ConditioningZeroOut`, `EmptySD3LatentImage`, `BasicGuider`, `BasicScheduler`, `KSampler`, `KSamplerSelect`, `RandomNoise`, `SamplerCustomAdvanced`, `ManualSigmas`, `ModelAttentionBackend` |
| MiniMax and SeedVR2 | `PH3ImageConditioning`, `MiniMaxH3AddGuide`, `MiniMaxH3ImageToVideo`, `MiniMaxH3ReferenceToVideo`, `MiniMaxH3SigmaShift`, `SeedVR2Conditioning`, `SeedVR2Preprocess`, `SeedVR2PostProcessing`, `SeedVR2TemporalChunk`, `SeedVR2TemporalMerge` |
| Images | `LoadImage`, `GetImageSize`, `ImageScale`, `ImageScaleToMaxDimension`, `ImageFromBatch`, `BatchImagesNode`, `ImageBlend`, `ResizeAndPadImage`, `VAEEncode`, `VAEEncodeTiled`, `VAEDecode`, `VAEDecodeTiled`, `PreviewImage`, `SaveImage` |
| Video and audio | `CreateVideo`, `GetVideoComponents`, `Video Slice`, `SaveVideo`, `AudioConcat`, `EmptyAudio`, `TrimAudioDuration`, `VAEEncodeAudio`, `VAEDecodeAudio`, `LTXVConcatAVLatent` |
| Controls and text | `ComfyMathExpression`, `ComfySwitchNode`, `CustomCombo`, `SeedNode`, `PrimitiveBoolean`, `PrimitiveFloat`, `PrimitiveInt`, `PrimitiveString`, `PrimitiveStringMultiline`, `StringConcatenate`, `StringFormat`, `RegexReplace`, `PreviewAny` |

</details>
