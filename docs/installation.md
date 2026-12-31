# Installation and first run

[Collection](../README.md) · [Custom nodes](custom-nodes.md) · [Models](models.md) · [Troubleshooting](troubleshooting.md)

For a small first setup, try [P-H3 Natural Light](../workflows/minimax-h3/photo/README.md#01). It uses LFGG, three image model files and a manual text prompt. For motion without reference images, try [original 04](../workflows/minimax-h3/video/shots.md#04).

## 1. Check ComfyUI

Use the [ComfyUI installation guide](https://docs.comfy.org/installation/manual_install) or the installation options in the [official repository](https://github.com/Comfy-Org/ComfyUI). The development installation reported **ComfyUI 0.45.0**. All 39 files record frontend **1.59.1**. These are reference versions, with no minimum version established.

Use a frontend with subgraph support and a backend with the native nodes for your workflow. For example, H3 Photo needs **PH3ImageConditioning** and H3 Video uses **MiniMaxH3SigmaShift**. The photo graphs use native SeedVR2 nodes even when the finish switch starts off.

## 2. Install the packs for one workflow

1. Find your row in the [dependency table](custom-nodes.md). For **H3 Video 05C, 05D, 06, 07 and 07B**, review the [missing code](custom-nodes.md#local-extensions) first. Manager cannot supply the full graphs from public packs.
2. Use [ComfyUI's custom node instructions](https://docs.comfy.org/installation/install_custom_node) and each linked pack's README. Match the repository owner. If you install manually, install that pack's requirements into the Python environment running ComfyUI.
3. Restart your own backend after installing node packs, then reload the browser to pick up their frontend extensions. Look for import failures in the startup log.

### Configure LFGG

**Krea Interactive 01–06** can use **Manual** with **Literal** for a first run without library configuration. Configure the libraries below if you want to resolve file wildcards or styles.

**Prompt Composer** is present in the 14 other photo graphs and the six original video starters. It reads its libraries even when you type plain text with the writer off. The optional writers use a separate configuration section. H3 Video original 05 needs only the LFGG LoRA loader.

1. In the ComfyUI **user directory**, create `lfgg_nodes/config.json` if it doesn't exist. The standard location is `ComfyUI/user/lfgg_nodes/config.json`. Use the startup log to find a relocated user directory. Preserve any existing configuration.
2. Create a UTF-8 `styles.csv` with the exact first line `name,prompt,negative_prompt`. A header-only file and an existing empty `wildcards` directory are enough to begin.
3. Use absolute paths on the **server** for both entries. Replace the two examples below. The JSON contains both supported sections. You can omit the assistant section for manual work.

```json
{
  "prompt_composer": {
    "styles_csv": "/absolute/path/to/styles.csv",
    "wildcards": "/absolute/path/to/wildcards"
  },
  "prompt_assistant": {
    "skills_roots": []
  }
}
```

Use forward slashes or escaped backslashes for Windows paths. Click **Refresh libraries** in the composer after editing. The [LFGG README](https://github.com/lfelipegg/comfyui-lfgg-nodes) describes wildcard syntax, configuration and server options.

### Optional writing assistant

| Workflow | Saved writing mode | Use your own prompt without a writer |
| --- | --- | --- |
| Krea original 01, both H3 photos, original video starters | Off | Leave **Use LLM** off. |
| Krea originals 02–06 | On | Turn **Use LLM** off. Supply the finished description or edit instruction. |
| Krea Studio 01–06 | Direct · Balanced (01–02) or Preserve (03–06) · Full | Choose **0 Manual**, leave concepts off and put every constraint in the main prompt. |
| Krea Interactive 01–06 | Blank applied prompt | Choose **Open Studio → Assistance → Manual**, enable **Literal**, then **Review prompt → Apply**. |
| H3 Video Studio 01–05 including 02C | Direct · Wild · Full | Choose **0 Manual**, disable concepts and put every constraint in the main prompt. |
| 05C and 05D | Imagine · Wild · Full | Use the same Manual settings. |
| H3 Video 06 | Manual · Preserve · Full, saved conditioning | Keep stored conditioning or select **Review prompt and pictures** to supply new text. |
| H3 Video original 05, 07 and 07B | No assistant | 05 uses the continuation prompt. The repair panels have their own procedures. |

For assisted modes, run a [llama.cpp server](https://github.com/ggml-org/llama.cpp/tree/master/tools/server) separately. The example configuration uses LFGG's default local server settings. For a different origin, set `prompt_assistant.server.base_url` using the pack's instructions. Keep server credentials in the local configuration. Use a vision-capable model when the assistant receives pictures. LFGG sends the connected images, prompts and any attached skills to the configured server.

> [!WARNING]
> Krea Studio and Krea original 01 store a local writer model ID. Replace it with one your server offers. Other Prompt Assistant graphs use **server default**, which under LFGG's **share** policy can unload all loaded router models. On a shared server, select an explicit model ID in **each** assistant before running. Open the writer and concept subgraphs to check every stage.

With **share**, LFGG frees ComfyUI model memory before the request and asks a router to release the writer afterward. **keep_llm_loaded** keeps the writer available between stages. **off** skips memory management. In a single-model server, allow room for the writer alongside ComfyUI. Assistant calls in the same ComfyUI process run one at a time.

Only Krea **originals 01 and 02** request `scenario-maker-krea-2` on their director node. For this assisted path, point `skills_roots` at the absolute path of the `skills` directory from [LFGG Skills](https://github.com/lfelipegg/lfgg-skills). Check that its child `scenario-maker-krea-2/SKILL.md` is visible on the server and allowed by any configured skill list. Alternatively, clear that director's **skills** field to use just the embedded instructions. Manual prompting needs no skill.

**Krea Interactive** uses the Prompt Assistant server configuration with a loopback address. The default writer is `Qwen4-35B-A3B-abliterated-Mix-31G`. Under **Local writer → Specialists…**, list local models, select a model for a role or save a preset. Optional skills must be explicitly listed in `prompt_assistant.skills`. To use a separate model for picture inspection, set `LFGG_DIRECTOR_VISION_MODEL` to its local model ID before starting ComfyUI.

### Interactive templates

You can open an individual Interactive JSON directly. For **References → Use as primary source**, copy the six Interactive files from [Krea 2 Photo](../workflows/krea-2/photo/README.md#interactive-director-studio) into the active ComfyUI profile's **Krea 2 - Photo** workflow folder. The default path is `ComfyUI/user/default/workflows/Krea 2 - Photo/`. Preserve their exact filenames so the editor can find 03–06. Save personal changes under a different name.

## 3. Load the models and workflow

1. Place the files for the selected recipe in the [model folders](models.md). Refresh ComfyUI's model lists. A quantized encoder and an optional writing model have different jobs.
2. From a workflow guide, open the JSON, use GitHub's **Download raw file** and drag the saved file onto the canvas. These are editable UI graphs with nested subgraphs. An API client needs a separately exported API prompt.
3. Check every model selector, including the optional finish group. Select the installed file if your folder names differ. Keep the optional LoRA rows empty for the first run.
4. Upload your pictures to replace `source.png`, `picture-1.png` through `picture-4.png`, or `example.png` as applicable. In both Krea Studio editions of 03–06, replace the Workshop or Kitchen image in **Source photograph**. Match the roles in the guide. A disabled reference slot may still need a valid filename for validation.
5. For video, check the CRT folder below. For [Krea Interactive](../workflows/krea-2/photo/README.md#interactive-director-studio), review the source on 03–06 and **Apply** the prompt before queueing. To skip the writer in Studio graphs with pause controls, choose **0 Manual**, leave concepts off and set **Final** to **Pause**.
6. Save a working copy and press **Run**. When a review box stops, read the text and click **Continue** inside it. See the Director Studio walkthrough for [Krea Photo](../workflows/krea-2/photo/README.md#director-studio) or [H3 Video](../workflows/minimax-h3/video/shots.md#director-studio). 07 and 07B use panel buttons instead.

## 4. Keep the outputs together

Photo savers use ComfyUI's configured output directory. Video starters and both 05 graphs save the MP4 under `minimax/H3 Video/<workflow>/Base/` there. Their CRT nodes resolve a relative `folder_path` from the server process's **working directory**.

- The default CRT path is `output/minimax/H3 Video/<workflow>/Takes`. If your launcher starts outside the ComfyUI directory or you set a different output root, point the saver to the corresponding **absolute** folder on your server.
- Give each run a new subfolder in CRT, starting from `Take 01`. Retain the original input stills in order. Confirm an actual state file exists before discarding a session.
- Both 05 loaders start at index **0** with `REPLACE_WITH_TAKE_FOLDER`. Choose the folder directly containing the desired state, including the take subfolder. [Check the filename and ending](../workflows/minimax-h3/video/finishing.md#05) before rendering.
- For movies and repairs, keep numbered directories and sidecars together. Follow the [compatibility diagram](../workflows/minimax-h3/video/README.md#what-can-i-open-next) when selecting the next graph.
