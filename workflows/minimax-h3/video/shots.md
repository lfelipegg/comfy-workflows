# MiniMax H3 · Start a shot

[Video catalog](README.md) · [Installation](../../../docs/installation.md) · [Models](../../../docs/models.md) · [Custom nodes](../../../docs/custom-nodes.md) · [Troubleshooting](../../../docs/troubleshooting.md)

All twelve workflows here make a new take with sound. None needs an earlier video or latent file. Choose by what you already have and how much control you need over the opening.

| Starting material | Original · write the shot yourself | Director Studio · review the writer's draft |
| --- | --- | --- |
| One photograph | [01 Animate a Photo](#01) | [01 Studio](#01-studio) |
| A subject, outfit and place | [02 Direct a Reference Shot](#02) | [02C Director Studio](#02c) |
| Two people sharing a prop | [02B Direct Two Subjects](#02b) | [02B Studio](#02b-studio) |
| A specific start and finish | [03 First and Last Frames](#03) | [03 Studio](#03-studio) |
| A pose you want to hit partway through | [03B Three Frame Storyboard](#03b) | [03B Studio](#03b-studio) |
| A written scene | [04 Text to Video](#04) | [04 Studio](#04-studio) |

## Before the first take

1. **Match the model to the workflow.** All use the H3 Qwen3-VL encoder in `minimax` mode, the FP16 video VAE and the FP32 audio VAE. See [exact filenames and folders](../../../docs/models.md). The separate writing model never replaces the H3 encoder.
2. **Check the nodes.** All twelve use LFGG, KJNodes (including the H3 token counter) and CRT for saving state. Originals use LFGG Prompt Composer, which needs its local styles CSV and wildcard directory even for plain text. Studio adds Impact Pack and Pixaroma Pause Text. See [setup](../../../docs/installation.md) before queueing.
3. **Replace every image placeholder.** Use the loaders in order. ComfyUI can check filenames even on a switched-off branch. In an inactive slot, select an existing picture again and keep the slot disabled.
4. **Name the take.** In **Save AV and conditioning**, give each run its own subfolder. Check the base path before rendering, especially with portable launchers. See [what gets saved](#save-a-take).

| Files, including both editions | Diffusion model | Starting schedule | Conditioning |
| --- | --- | --- | --- |
| 01, 02, 02B, 02C, 03B | Ref2VA Beta7 Fix1 | 8 steps, `euler` / `simple` | Whole-shot pictures with `match` sizing, plus guides where indicated |
| 03, 04 | FL2VA | 20 steps, `res_multistep` / `simple` | Two endpoints in 03, both frame inputs empty in 04 |

Keep the saved **1 MP** budget, **32 px** alignment, **video/audio shifts 12/3**, **denoise 1.0** and **fixed generation seed 99009** for a first comparison. The size controls round each dimension down to fit the grid. For example, 16:9 at 1 MP gives 1344 × 768. Check the calculated canvas before framing a tight crop.

The LoRA stack has no enabled rows. A name in the add menu has no effect on the take. The graphs select dense `comfy kitchen attention`. The matching core node falls back to PyTorch attention if that backend is unavailable.

At **24 fps** the length rounds to a whole frame and then up to the next valid `17n + 5` count. The originals request **5 s** (124 frames, 5.167 s). These Studio files request **10 s** (243 frames, 10.125 s). Edit **Requested seconds**, leaving the connected length input alone. To compare two editions, match duration, canvas, guides, final text and seed.

### Prompting in the originals

Leave **Use LLM** off and write in **Original user prompt**. The composer resolves any style or wildcard tokens. Its fixed seed `261225` controls wildcard choices. **Run** sends the result to H3 and starts rendering. **Final prompt** shows the wording used.

For a single writing pass, configure [LFGG Prompt Assistant](../../../docs/custom-nodes.md), select your server's model inside **Local LLM** and turn **Use LLM** on. The writer starts at seed `264390`, temperature `0.25`. **Creative mode** starts at Preserve, except for 04's Balanced. It affects this pass only. To inspect a rewrite first, queue just the **Final prompt** preview with **Queue Selected Output Nodes**. Copy the text into **Original user prompt** and switch the LLM off to keep it for later takes.

## Director Studio

The six Studio starters open at **3 Direct · Wild · Full**, with **Auto** structure and format. They use LFGG Prompt Assistant for writing. Select a model from your own server in each active assistant inside the **Director** and **Concept writer** subgraphs. Picture analysis requires vision support. Use **0 Manual** to work without a writing server.

### From brief to render

1. **Select the sources and timing.** A *reference* supplies information throughout the shot. A *guide* asks for a composition at a particular time. A photo can serve both purposes. Choose **Source**, a numbered picture or **Ratio** where available. Ratio has its own MP control. The writer receives the calculated size and running time.
2. **Describe the action.** Use English or Spanish in **Original prompt**. Put a non-negotiable detail such as “only the left hand touches the latch” in **Must preserve / Avoid**. Quote exact dialogue and name the speaker. The assisted writer aims for English direction and keeps quoted lines in their original language. Check both the draft and the spoken result.
3. **Set the writing controls.** Use the **choice** row of each selector. Editing its numbered option rows changes the menu. For a first run leave **Generate three concepts** off, **Ideas** on **Pass** and **Final** on **Pause**.
4. **Press Run in the ComfyUI browser.** Read **Final**. Check picture tags, screen direction, contact, timing and any invented objects. Edit the text in that box. Open the director subgraph to inspect the working notes produced in Full at levels 3–5.
5. **Press Continue inside Final.** Pixaroma submits the edited text to the render stage and skips rewriting. A fresh **Run** with Pause can replace your edits. Save your approved words with the take. Saving the workflow also retains the text in its review boxes.

> **The review stops depend on Pixaroma's browser extension.** A direct API submission does not provide the same pause. Separate writing and rendering into distinct submissions if you need review outside the browser.

### How much should the writer invent?

| Assistance | Give it | Full writing passes, excluding optional concepts |
| --- | --- | --- |
| 0 Manual | The entire final prompt, including every constraint | 0. The original goes straight to Final. Other writing fields are skipped. |
| 1 Polish | A finished shot that needs clearer phrasing | 1 text edit. It can read role labels but skips visual analysis and ignores Creativity. |
| 2 Elaborate | A defined action with a few details missing | 1 expansion with the available inputs |
| 3 Direct | An action that needs staging, camera movement or timed sound | 2. Analyze the references or plan the text-only shot, then write it. |
| 4 Create | A loose premise | 3. Analyze or plan, develop a scene, then refine it. |
| 5 Imagine | Just the available references or a minimal constraint | 3. Analyze or plan, invent the action, then refine it. |

**Fast** uses one pass at assisted levels. **Creativity** governs choices the brief leaves open. Preserve stays close to the evidence, Balanced adds grounded detail, Explore allows a surprise, Wild encourages bold staging and Unbound allows more unusual ideas. Try **Create + Preserve** for a restrained scene from a short premise. These directions guide the writer. Always read what it produced.

<details>
<summary>Camera, speech, shot structure and prompt format</summary>

Open **Camera, mood, speech and sound** to set mood, camera, motion intensity, visual treatment, dialogue and audio. These start on **Auto**. Choose **Supplied only** to limit dialogue to your lines, **None** for no speech or **Invent** to let the writer add a line. Language and accent fields apply to invented speech.

**Continuous Take** asks the writer to avoid cuts. **Multiple Shots** asks for explicit cuts within this one generated clip. It creates no separate movie files. **Auto** favors continuous action.

**Natural** requests a paragraph. **Structured H3** separates subjects, summary, continuity, action, sound and music into six sections. **Timeline** requests contiguous time ranges through the actual end of the take, usually in three beats. **Auto** lets the writer choose. Check for a preamble, repeated directions or gaps between time ranges.

</details>

### Explore ideas and repeat a take

| Goal | Three concepts | Ideas | Final | Next action |
| --- | --- | --- | --- | --- |
| Review the prompt | Off | Pass | Pause | Run, edit Final, then Continue there. |
| Render directly | Off | Pass | Pass | Run. Choose Manual first for exact wording with no writing calls. |
| Choose a concept | On | Pause | Pause | Use assisted writing. Run, edit the options, choose A, B or C in **Develop this concept**, then Continue in Ideas. Review Final and Continue again. |
| Rewrite one idea | On | Keep | Pause | Keep the selected letter and change **Writer seed**. |
| Vary the video only | Off | Pass | Keep | Check the text already in Final, change the take folder and change **Generation seed**. |

Concept generation adds one writing call. Keep three lines starting with `# `, one per idea, with no heading above them. The selector splits on that character. Leave multiline on. Change **Concept seed** `17131` for different options, **Writer seed** `264390` for new wording or **Generation seed** `99009` for new video noise. **Regenerate** can change upstream seeds too.

**Reset Final to Pause before changing a source, brief, role, duration or concept.** Keep uses the existing box contents and can skip an earlier review stop. Reset Ideas to Pause for fresh concepts or Pass when concepts are off.

## Animate a photo

<a id="01"></a>

### 01 · Original

[01 Animate a Photo.json](01%20Animate%20a%20Photo.json) · Fix1 · 5 s

1. Load one still in **Source photograph**. Its aspect sets the canvas. Start here for a gesture that should begin in the photographed pose.
2. Leave **First frame guide** on. H3 receives the photo as a reference for the whole take and a prepared crop as a frame-zero guide.
3. Write one movement and its resting pose. Run and check the face before and after any occlusion. If you need a different opening, switch off the guide and repeat with the same seed. The reference stays active.

> The violin maker in `<Picture 1>` turns toward the open door, sets the plane down and looks back at the bench. The camera stays level. One wooden tap, then the hum of the room.

<a id="01-studio"></a>

### 01 · Director Studio

[01 Studio JSON](01%20-%20Director%20Studio%20-%20Animate%20a%20Photo.json) · Fix1 · 10 s

1. Load the photograph. Studio selects a single frame, initially frame 0. Start with **Character**, **Source** canvas and **Guide opening with Picture 1** on.
2. Use **Reference details** to say what should survive movement. The saved text asks for identity, clothing and light. A change to **Ratio** can crop the opening, so leave space around hands and faces.
3. Run, check that Final starts in the visible pose, then Continue. If the character needs a separate wardrobe or location, move to [02C](#02c).

> The maker in `<Picture 1>` notices someone outside, pauses, then nods once. Keep both hands on the bench and let the camera ease closer. A bicycle bell sounds outside.

## Direct a reference shot

<a id="02"></a>

### 02 · Original

[02 Direct a Reference Shot.json](02%20Direct%20a%20Reference%20Shot.json) · Fix1 · 5 s

1. Load **subject**, **wardrobe**, **location** in that order. Picture 3 sets the shape. Use these as simultaneous sources for a new composition.
2. Name each picture's contribution explicitly. Leave **Anchor the opening** off so the model can stage the subject in the new outfit and setting.
3. Run and check the outfit, face and background separately. If you need Picture 1's pose, turn the anchor on. Its original clothing and surroundings can then carry into the shot.

> The courier from `<Picture 1>` wears the yellow raincoat from `<Picture 2>` in the empty arcade from `<Picture 3>`. The camera tracks sideways as she folds her umbrella. A click as it locks, with rain beyond the arches.

<a id="02c"></a>

### 02C · Director Studio

[02C Director Studio JSON](02C%20-%20Director%20Studio.json) · Fix1 · 10 s

Use this Studio counterpart to 02 when the sources compete, or when you want to assign different roles.

1. Load one to four pictures from the first slot onward. **Use the first N pictures** starts at **3**. The default roles are Character, Clothing and Environment, with an optional fourth Object. Each contributes its first frame.
2. Change **Role** and **Details** for each source. For example, use Clothing with “coat only, leave the wearer's face and trousers out.” Other choices include Auto, Pose or action, Lighting, Visual style and Custom. Update all `<Picture N>` tags after changing the count.
3. Start with **Picture 3** for **Canvas** and the opening guide off. When the chosen source is inactive the last active picture sets the shape. The guide always uses Picture 1.
4. Run and inspect the reference analysis for conflicting cues. In Final, remove any extra cast or borrowed accessories before continuing. For two interacting leads use [02B Studio](#02b-studio).

> Follow the cyclist from `<Picture 1>` wearing only the blue scarf from `<Picture 2>`. She walks her bike through the station from `<Picture 3>` and stops under the clock. The wheel ticks slow to silence.

## Direct two subjects

<a id="02b"></a>

### 02B · Original

[02B Direct Two Subjects.json](02B%20Direct%20Two%20Subjects.json) · Fix1 · 5 s

1. Load the left person, right person, shared prop and location separately. Picture 4 sets the canvas. This edition leaves the opening free.
2. Describe who starts with the object, who receives it and when the first hand lets go. Give each person a distinct screen position and keep the camera on one side.
3. Run. Step through the transfer and check ownership, fingers and both faces. If identities swap, simplify the action before changing the seed.

> At the counter in `<Picture 4>`, the clerk from `<Picture 1>` on the left slides the brass key from `<Picture 3>` to the traveler from `<Picture 2>` on the right. The traveler stops it with one finger. The scraping sound stops too. Hold both faces in view.

<a id="02b-studio"></a>

### 02B · Director Studio

[02B Studio JSON](02B%20-%20Director%20Studio%20-%20Direct%20Two%20Subjects.json) · Fix1 · 10 s

1. Keep **4** active pictures with roles **Character, Character, Object, Environment**. Check the left and right assignments in **Details**. Reverse them there too if you reverse the staging.
2. Use **Picture 4** for the canvas. Studio adds an optional frame-zero guide from the first subject. Leave it off for a two-shot.
3. Run and check the proposed handoff in Final. Fix ambiguous pronouns and assign each spoken line to one person. Continue, then compare mouth movement against the words you actually hear.

> On the platform from `<Picture 4>`, the person on the left in `<Picture 1>` holds out the ticket from `<Picture 3>`. The conductor on the right in `<Picture 2>` grips its free edge before the traveler lets go. The conductor says “Gracias.” A train idles behind them.

<details>
<summary>Extra reference sockets in the original 02 and 02B</summary>

The native Ref2VA node accepts up to nine pictures. Connected pictures are numbered consecutively from 1. Keep **match** initially. It limits each reference to the generation area while retaining aspect. **max** can add many tokens. Check **Sequence tokens** before raising the budget. The original writer sees only the three or four pictures wired to it, so use manual text for extra inputs.

For motion reference, feed 24 fps frames to the first reference video input and use `<Video 1>`. A soundtrack on the matching video-audio socket takes `<Audio 1>`. The first separate voice then takes `<Audio 2>`, or `<Audio 1>` if there is no soundtrack. These sockets are empty in the saved workflows.

</details>

## First and last frames

<a id="03"></a>

### 03 · Original

[03 First and Last Frames.json](03%20First%20and%20Last%20Frames.json) · FL2VA · 5 s

1. Choose opening and closing stills that show the same scene. The opening sets the shape. Both inputs are center-cropped to fit.
2. Queue just the two **Actual anchor crop** previews to check the edges. The optional original writer sees the source images before cropping. Write a physical transition in plain language without picture tags.
3. Run. FL2VA places the guides at the actual first and last frames. Check that the object reaches its destination and the framing settles. A guide can still differ from the generated pixels.

> A breeze lifts the loose page from the right side of the notebook, curls it over the spine and settles it on the left. Hold the overhead view. A dry flutter fades as the paper lands.

<a id="03-studio"></a>

### 03 · Director Studio

[03 Studio JSON](03%20-%20Director%20Studio%20-%20First%20and%20Last%20Frames.json) · FL2VA · 10 s

1. Load both endpoint images and choose one frame from each. Start with **Source** for the opening aspect. If you choose **Ratio**, check both crops for lost edge detail.
2. Use **Continuity** to identify fixed landmarks and lighting. The visual writer and FL2VA receive the same crops in this version.
3. Run. Check the previews and Final for a believable path between them. Remove any numbered tags and Continue. If the action has to pass through a specific pose, try [03B](#03b).

> A potter's hand enters from the right, turns the bowl until its painted bird faces the camera, then leaves the shot. Keep the table edge and window reflection still. A soft ceramic scrape ends with the turn.

## Three frame storyboard

<a id="03b"></a>

### 03B · Original

[03B Three Frame Storyboard.json](03B%20Three%20Frame%20Storyboard.json) · Fix1 · 5 s

1. Load the opening, intermediate pose and ending in time order. Select one frame per source, initially frame 0. The opening sets the aspect and serves as the only whole-shot reference. All three act as timed guides, center-cropped to the canvas.
2. Keep **Include middle guide** on at **50%**. The zero-based guide indices are **0, 62, 123**. The last guide uses `-1` so it follows the duration.
3. Describe one continuous movement without picture tags and run. To test the middle guide alone, keep the seed fixed and **Use LLM** off, then disable the middle guide. The optional original writer still sees all three images. Switching to 03 would also change the checkpoint and schedule.

> The skater bends low, rises into a jump with both knees tucked halfway through, then lands and rolls straight ahead. A wheel rattle gives way to silence in the air and one sharp clack on landing.

<a id="03b-studio"></a>

### 03B · Director Studio

[03B Studio JSON](03B%20-%20Director%20Studio%20-%20Three%20Frame%20Storyboard.json) · Fix1 · 10 s

1. Choose opening, middle and closing frames. Keep **Source** canvas and **Include middle** on. At **50%** the three guides land at **0, 121, 242**.
2. Move **Middle guide** earlier or later as a percentage of the interval between the endpoints. The graph rounds to an interior frame and passes the corresponding time to the writer. At the saved length the midpoint is about 5.042 seconds.
3. Run and check Final for a single continuous action. Continue to render. If the middle pose fights the motion, disable it here. This switch removes it from the writer, concept stage and H3 guides together. Reset Final to Pause before trying again.

> Follow the dancer through a slow turn. Her arms reach their highest point halfway around, then lower as she comes to rest facing the window. Keep the full figure in frame. One soft shoe squeak at the pivot.

## Text to video

<a id="04"></a>

### 04 · Original

[04 Text to Video.json](04%20Text%20to%20Video.json) · FL2VA · 5 s

1. Leave the two FL2VA frame inputs empty. Start at **16:9** or select **Custom** before editing the two ratio numbers.
2. Write the starting composition, one change, its visible result and a sound tied to it. Omit reference tags. The saved **Balanced** creative mode matters only if you enable the writer.
3. Run. Review the camera path and sound at the contact frame. If you need a repeatable subject across takes, switch to [01](#01) or [02](#02) with a reference.

> A low camera pans with a red canoe gliding past a wooden jetty at dawn. A single paddle stroke sends a ripple against the posts. Water slaps the wood as the canoe coasts out of frame.

<a id="04-studio"></a>

### 04 · Director Studio

[04 Studio JSON](04%20-%20Director%20Studio%20-%20Text%20to%20Video.json) · FL2VA · 10 s

1. Set the canvas, initially **16:9**. Add visual details in **Scene anchors** for assisted writing. Both image inputs stay empty. In Manual, put every detail in the original prompt.
2. Start with **Direct** for a defined action or choose **Imagine** to invent one. Full at level 3 or higher starts with a text plan in place of picture analysis.
3. Run. Review the subject, lighting and physical ending in Final. Remove references to unseen images and Continue. If you already know the precise ending composition, use [03 Studio](#03-studio) with both stills.

> A green tram rounds a tight bend in early morning fog. Track it from the opposite pavement until it stops beside an old station clock. Its brakes hiss, then the doors fold open. Hold on the empty steps.

## Save a take

For all twelve files, `<workflow>` is the full JSON filename without `.json`, including **Director Studio** where present.

| Output | Where to look |
| --- | --- |
| Native 24 fps clip with generated audio | `minimax/H3 Video/<workflow>/Base/Take…mp4` under the configured ComfyUI output directory |
| Video and audio latents plus conditioning | `output/minimax/H3 Video/<workflow>/Takes/Take 01/base.safetensors` relative to the server process's working directory |

CRT uses a filesystem path. Set **folder_path** explicitly if the server starts outside the ComfyUI directory or if your output root differs. **Overwrite** is off, so reusing a subfolder can give you `base_001.safetensors` and more. Verify that the file exists. For an MP4-only run you can mute the CRT saver. That run won't produce a state for 05. The MP4 counter and the CRT counter are independent. Record which two files go together, along with the final text, source pictures, order and seed. No interpolation, sharpening or upscale runs here.

With a Fix1 take and its CRT state, use [05 Continue a Take](finishing.md#05) for three reference pictures or [05 Studio](finishing.md#05-studio) for a variable count. For a movie from a compatible native MP4, see [05D Movie Studio](finishing.md#05d). For a second pass, including FL2VA, see [06 Refine a Take](finishing.md#06).

The starters save raw CRT state without a receipt binding it to the MP4. Matching filenames alone cannot unlock **Saved AV** in 06 or a new H3 repair in [07](finishing.md#07). Check [local extension requirements](../../../docs/custom-nodes.md) before planning those steps.
