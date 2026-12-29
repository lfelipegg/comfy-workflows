# MiniMax H3 · Video

[Collection](../../../README.md) · [Installation](../../../docs/installation.md) · [Models](../../../docs/models.md) · [Custom nodes](../../../docs/custom-nodes.md) · [Troubleshooting](../../../docs/troubleshooting.md)

Choose a row for the guide, or download a JSON directly. **Originals** start with manual wording. **[Director Studio](shots.md#director-studio)** lets you direct the writer and review the text in the browser. The shot guides compare the two versions side by side.

## Start a shot

All twelve make a new 24 fps take with generated sound. The original starters request five seconds. Studio requests ten. The usual first step is to match the duration and seed when comparing two versions.

| Guide | Starting material | Original JSON | Studio JSON |
| --- | --- | --- | --- |
| [01 · Animate a Photo](shots.md#01) | One still for identity and the opening pose | [01](01%20Animate%20a%20Photo.json) | [01 Studio](01%20-%20Director%20Studio%20-%20Animate%20a%20Photo.json) |
| [02 · Direct a Reference Shot](shots.md#02) | Subject, clothing and setting | [02](02%20Direct%20a%20Reference%20Shot.json) | [02C Director Studio](02C%20-%20Director%20Studio.json) |
| [02B · Direct Two Subjects](shots.md#02b) | Left and right subjects, prop and setting | [02B](02B%20Direct%20Two%20Subjects.json) | [02B Studio](02B%20-%20Director%20Studio%20-%20Direct%20Two%20Subjects.json) |
| [03 · First and Last Frames](shots.md#03) | Two endpoint compositions | [03](03%20First%20and%20Last%20Frames.json) | [03 Studio](03%20-%20Director%20Studio%20-%20First%20and%20Last%20Frames.json) |
| [03B · Three Frame Storyboard](shots.md#03b) | Opening, intermediate pose and ending | [03B](03B%20Three%20Frame%20Storyboard.json) | [03B Studio](03B%20-%20Director%20Studio%20-%20Three%20Frame%20Storyboard.json) |
| [04 · Text to Video](shots.md#04) | Words alone | [04](04%20Text%20to%20Video.json) | [04 Studio](04%20-%20Director%20Studio%20-%20Text%20to%20Video.json) |

[02C](shots.md#02c) is the flexible counterpart to 02. It lets you assign roles to one to four pictures. An extra picture can introduce a new subject or a conflicting cue, so start with the fewest pictures that explain the shot.

## Work with an existing take

| Guide | Source | JSON |
| --- | --- | --- |
| [05 · Continue a Take](finishing.md#05) | CRT audiovisual state and three pictures | [05](05%20Continue%20a%20Take.json) |
| [05 · Studio continuation](finishing.md#05-studio) | CRT state and one to four pictures | [05 Studio](05%20-%20Director%20Studio%20-%20Continue%20a%20Take.json) |
| [05C · Extend a Movie](finishing.md#05c) | Prepared numbered project, starting MP4 and manifest | [05C · local](05C%20-%20Director%20Studio%20-%20Extend%20a%20Movie.json) |
| [05D · Movie Studio](finishing.md#05d) | Compatible MP4 or existing project | [05D · local](05D%20-%20Director%20Studio%20-%20Movie%20Studio.json) |
| [06 · Refine a Take](finishing.md#06) | Native standalone MP4 or verified movie ending | [06 · local](06%20-%20Director%20Studio%20-%20Refine%20a%20Take.json) |
| [07 · Repair a Face](finishing.md#07) | Compatible clip to track, verified AV and conditioning to repair | [07 · local](07%20-%20Director%20Studio%20-%20Repair%20a%20Face.json) |
| [07B · LTX Face Repair](finishing.md#07b) | Eligible footage, approved track and portrait | [07B · local, experimental](07B%20-%20Director%20Studio%20-%20LTX%20Face%20Repair.json) |

**Local** means the canvas requires [unpublished modules](../../../docs/custom-nodes.md#local-extensions). The following diagram includes those paths so you can plan which files to keep.

## What can I open next?

```mermaid
flowchart TD
    start["01 / 02 / 02B / 02C / 03 / 03B / 04"] --> still["Standalone H3 MP4"]
    start --> state["CRT state in Takes"]
    state -->|Matching stills and new prompt| cont["05 or 05 Studio"]
    cont -->|Full B only| state
    cont --> joined["Joined A + B MP4"]
    still -->|Compatible MP4| studio["05D Movie Studio"]
    joined -->|Rebuild motion| studio
    prepared["Cut 0000 and start.json"] --> cuts["05C Extend a Movie"]
    cuts --> pair["Movie cut and verified state"]
    studio --> pair
    pair -->|Extend or branch| studio
    still -->|Reconstruct and recondition| refine["06 Refine a Take"]
    pair -->|Refine visible ending| refine
    refine -->|H3 methods| version["Refined movie and state"]
    version -->|New project| studio
    refine -->|Standalone only| compare["SeedVR2 or RTX comparison"]
    pair -->|Saved conditioning| repair["07 Repair a Face"]
    version -->|With saved conditioning| repair
    still -->|Approved track and portrait| ltx["07B LTX Face Repair"]
    pair -->|Eligible ending and portrait| ltx
```

**Keep the right state.** A starter writes separate files for viewing and continuation. The state carries the sampled picture and sound plus conditioning. [05](finishing.md#05) carries motion from that state and samples the next segment with fresh conditioning. Its joined MP4 contains both parts, while its new state represents the second part only. For a cumulative movie, use the joined MP4 in 05D.

**Check the pair.** The movie tools check that a saved segment belongs to the exact MP4. The [starter saver](shots.md#save-a-take) alone doesn't record that binding. Use 06's reconstruction path on eligible standalone footage. Use a verified pair for a cumulative ending. Native 07 also requires the original conditioning. Both face repairs and decoded comparisons produce viewing copies. Keep the source for future edits.

For eligibility, timing and the files that must stay together, see [the continuation and finishing guide](finishing.md#what-carries-over).
