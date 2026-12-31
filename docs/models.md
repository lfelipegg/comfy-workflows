# Model files

[Collection](../README.md) · [Installation](installation.md) · [Custom nodes](custom-nodes.md) · [Troubleshooting](troubleshooting.md)

Paths below are relative to **`ComfyUI/models/`**. They reflect the saved loaders, with forward slashes for readability. If your file has another name or your system lists a different separator, select it again in ComfyUI. Check capitalization on Linux. The face tools have stricter lookup rules.

The links point to publisher file listings or file pages. Check access and terms there. No weights are included. A matching name doesn't guarantee that a public release is identical to a local file.

## Krea 2 photo

All three editions of each Krea workflow use the same image models. Choose one diffusion model, add the common encoder and VAE, then add the edit LoRA for **03–05** only.

| Use | Saved path | Source |
| --- | --- | --- |
| 01, 03, 04, 06 · Turbo | `diffusion_models/Krea 2/krea2TurboOfficialComfy_krea2TurboBf16.safetensors` | Local filename. [Comfy-Org Krea 2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/diffusion_models) lists `krea2_turbo_bf16.safetensors`. Select the public BF16 Turbo file in the loader if using that release. |
| 02 · Kroma | `diffusion_models/Krea 2/kroma-v0.3.1-turbo-opd.safetensors` | [lodestones · Kroma v0.3.1](https://huggingface.co/lodestones/Kroma/blob/main/kroma-v0.3.1-turbo-opd.safetensors) |
| 05 · RAW | `diffusion_models/Krea 2/raw.safetensors` | [Krea · Krea 2 Raw](https://huggingface.co/krea/Krea-2-Raw/tree/main) |
| All · CLIP type `krea2` | `text_encoders/qwen3vl_4b_fp8_scaled.safetensors` | [Comfy-Org · encoder](https://huggingface.co/Comfy-Org/Krea-2/blob/main/text_encoders/qwen3vl_4b_fp8_scaled.safetensors) |
| All · image VAE | `vae/qwen_image_vae.safetensors` | [Comfy-Org · VAE](https://huggingface.co/Comfy-Org/Krea-2/tree/main/vae) |
| 03–05 · model-only LoRA | `loras/Krea 2/Krea 2 Identity Edit/krea2_identity_edit_v1_2.safetensors` | [conradlocke · Identity Edit v1.2](https://huggingface.co/conradlocke/krea2-identity-edit/blob/main/krea2_identity_edit_v1_2.safetensors) at strength 1.0 |

All three editions of 01 open with [SeedVR2](#seedvr2) enabled. All 18 Krea files start with an empty LFGG LoRA list. The picker can display a filename without applying it. The dedicated Identity Edit loader is independent.

## P-H3 photo

Use the standalone image set for **both H3 photo workflows** and for **07B's portrait guides**. The loaders in the two photo graphs specify these subfolders.

| Role | Saved path | Source |
| --- | --- | --- |
| Diffusion | `diffusion_models/MiniMax/p-h3-image_int8_convrot.safetensors` | [Pruna AI · diffusion models](https://huggingface.co/PrunaAI/P-Image-OSS-Comfy/tree/main/diffusion_models) |
| CLIP type `minimax` | `text_encoders/p-h3-image_text_encoder_int8_convrot.safetensors` | [Pruna AI · text encoders](https://huggingface.co/PrunaAI/P-Image-OSS-Comfy/tree/main/text_encoders) |
| VAE | `vae/minimax/p-h3-image_vae_bf16.safetensors` | [Pruna AI · VAEs](https://huggingface.co/PrunaAI/P-Image-OSS-Comfy/tree/main/vae) |

Use the **p-h3-image** files within those listings. The graph has no separate image LoRA or prompt upsampler requirement. SeedVR2 starts off.

## H3 video

For **01 through 05D**, take the three shared files and **one** checkpoint. The FL2VA graph can take both endpoints or leave them empty. The reference graphs use the eight-step Fix1 checkpoint.

| Use | Saved path | Source |
| --- | --- | --- |
| 01, 02, 02B, 02C, 03B, 05, 05C, 05D · Fix1 | `diffusion_models/MiniMax/10Eros_Max_h3_8stepTURBO_beta7_fix1-native_int8_protected_edges_HQ.safetensors` | [TenStrip · Beta7 Fix1 INT8 HQ](https://huggingface.co/TenStrip/10Eros-Max/blob/main/10Eros_Max_h3_8stepTURBO_beta7_fix1-native_int8_protected_edges_HQ.safetensors) |
| 03, 04 · FL2VA | `diffusion_models/MiniMax/minimax_h3_fl2va_pruned_int8_convrot.safetensors` | [Comfy-Org · FL2VA](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) |
| Shared · CLIP type `minimax` | `text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | [Comfy-Org · video encoder](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) |
| Shared · video VAE | `vae/minimax_h3_video_vae_fp16.safetensors` | [Comfy-Org · VAEs](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) |
| Shared · audio VAE | `vae/minimax_h3_audio_vae_fp32.safetensors` | [Comfy-Org · VAEs](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) |

**06** contains both checkpoints. Match the original model family when sampling. A verified state with saved conditioning can skip fresh encoding. Reconstructing an MP4 uses both VAEs. Rewriting the prompt or replacing references requires the encoder.

- The two **3D** methods use `latent_upscale_models/minimax_h3_latent_upscaler_3d_fp16.safetensors`. The [LBH-123-AI release revision](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/blob/27236837051793bc7cccf628e5936c6110361dab/minimax_h3_latent_upscaler_3d_fp16.safetensors) lists that exact file. The loader is native. **3D upscale only** skips diffusion sampling.
- **SeedVR2** uses the two files below. The two **RTX** methods use [NVIDIA VFX](custom-nodes.md#third-party-packs). No separate RTX checkpoint is selected in the graph.
- These are execution requirements. ComfyUI can still validate connected loaders on inactive branches. The complete 06 canvas also needs [local code](custom-nodes.md#local-extensions).

## SeedVR2

Krea 01 uses this finish by default. Krea 02–06 and both H3 photos have it switched off. Video 06 offers it as a standalone comparison method.

| Role | Saved path | Source |
| --- | --- | --- |
| Native 7B diffusion model | `diffusion_models/seedvr2_7b_native_fp16.safetensors` | Local repack. [Comfy-Org SeedVR2](https://huggingface.co/Comfy-Org/SeedVR2/tree/main/diffusion_models) lists the native `seedvr2_7b_fp16.safetensors` as a candidate to select. |
| VAE | `vae/seedvr2_ema_vae_fp16.safetensors` | [Comfy-Org · SeedVR2 VAE](https://huggingface.co/Comfy-Org/SeedVR2/tree/main/vae) |

The local 7B file combines the FP16 weights with positive and negative conditioning tensors. Renaming a bare EMA checkpoint won't supply them. The public native alternative has a different filename and hasn't been compared in these copies. Use the core SeedVR2 nodes. For a photo without restoration, see [how to isolate the base path](troubleshooting.md#missing-weights).

## Face repair

07 and 07B use the local tracking panel. Detection and repair happen inside extensions, so these files won't all be obvious from the canvas.

| Use | Path | Source or status |
| --- | --- | --- |
| Both · face detection | `ultralytics/bbox/face_yolov8m.pt` | [Bingsu · ADetailer](https://huggingface.co/Bingsu/adetailer/blob/main/face_yolov8m.pt) |
| Both · hand protection | `ultralytics/segm/PitHandDetailer-v1b-seg.pt` | Original download unverified. Needed with Auto protection. With protection off, check every crossing manually. |
| 07 · native sampling | Fix1 and the H3 video VAE above | The panel expects the exact registered paths, including the `MiniMax/` subfolder. It also needs a verified state with conditioning. |
| 07B · guide generation | All three [P-H3 photo files](#p-h3-photo) | A guide preview runs the image editor. |
| 07B · video diffusion | `diffusion_models/ltx-2.5-KOVA-RealismRemix-TV-v2-unanimed-distilled-int8-convrot.safetensors` | Exact publisher download unverified. |
| 07B · encoder | `text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` | Exact publisher download unverified. |
| 07B · preferred VAEs | `vae/ltx-2.5-video-vae-conv-bf16.safetensors` and `vae/ltx-2.5-audio-vae-bf16.safetensors` | [Lightricks · LTX 2.5 VAEs](https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae). Access may require authorization. |

07B looks for each basename in its model category and flags duplicate matches. Its explicit VAE fallbacks are `vae/LTX23_video_vae_bf16.safetensors` and `vae/LTX23_audio_vae_bf16.safetensors`. No verified download is supplied for those exact filenames. There is no generic LTX checkpoint fallback in the panel.

## Writing model

The optional [LFGG writer](installation.md#optional-writing-assistant) uses a model served by your own `llama-server`. It has no required checkpoint in ComfyUI's model folders. Selecting Manual or turning **Use LLM** off still leaves the workflow's image or video text encoder in use.
