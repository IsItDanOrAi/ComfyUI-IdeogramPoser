NOTE: This project isn't dead, but a MUCH bigger project that will help implement this became the natural path. Watch my other repos for news. 

# ComfyUI-IdeogramPoser

**A 3D pose + camera editor that turns a posed scene into structured, compositional prompts for Ideogram 4.**

Pose a 3D figure, frame it with a real camera, drop in prop boxes, pick a palette — and the pack translates all of that into the bbox-and-cinematography JSON that Ideogram 4 understands, so you get repeatable control over *where* things sit in frame, *how* they're shot, and *what* the color treatment is.

<!-- IMAGE: hero shot — the 3D editor on the left, the generated Ideogram image on the right -->

---

<img width="1824" height="61" alt="Caution-GH" src="https://github.com/user-attachments/assets/e8be55c5-3cf8-4875-b4b1-2c9de2acb4a1" />


## ⚠️ Read this first — this is experimental

This pack is **completely experimental**, and it's important to understand *why* before you judge the results.

Ideogram 4 is a text-to-image model. It is **not** officially designed to accept externally-authored, structured compositional control — there's no public "place this subject in this box, shoot it on a 85mm lens, blur the background this much" API. What this pack does is **coax** that structure into the prompt format Ideogram does accept (a JSON-ish layout of labelled regions on a 0–1000 grid, plus cinematography described in language the model responds to), and then the model honors it **to varying degrees**.

In practice:

- **Lands reliably:** overall framing / shot size, camera angle and height, aspect ratio, color palette and grade, and depth-of-field / background blur.
- **Softer suggestions:** precise bbox placement of small elements, exact joint angles, and fine prop positioning — Ideogram treats these as strong hints, not hard constraints.
- **Removed because it fights the system:** fisheye and hard Dutch-tilt. Geometric lens distortion warps the frame in a way that conflicts with the axis-aligned boxes and tends to wash the composition out. The code is still in the source, just not exposed in the UI.

**Bottom line:** treat this as a creative-control experiment, not a deterministic renderer. The same scene can vary run to run. When something doesn't land, it's usually the model exercising its own judgment, not a bug in the pack.

<!-- IMAGE: example of a control that lands well (framing/DoF) vs one that varies -->

<img width="1824" height="61" alt="Caution-GH" src="https://github.com/user-attachments/assets/da540456-8915-46a8-97e1-dbd80a16f932" />

---

## What's in the pipeline

A typical flow goes:

1. **Ideogram Pose Editor** — pose the figure, set the camera, add prop boxes. → outputs keypoints, object boxes, control maps.
2. **Keypoints → Ideogram Context** — turns the pose + live camera into an Ideogram JSON skeleton and a text context block.
3. **A filler** — either the no-LLM **Template Filler** (deterministic) or the LLM path (**Prompt Assembler** → your LLM node → back in).
4. **Palette** (optional) — **Palette Studio** to build/extract colors, **Palette Apply** to bake them in.
5. **Objects** (optional) — **Object Context** / **Object Merger** to weave prop boxes into the scene.
6. Send the assembled prompt to your Ideogram 4 generation node.

<!-- IMAGE: full node graph / example workflow screenshot -->

---

## Installation

1. Clone or copy this folder into `ComfyUI/custom_nodes/`.
2. Restart ComfyUI.
3. The nodes appear under the **IdeogramPoser** category.

**Requirements**

- ComfyUI (recent build).
- Access to an Ideogram 4 generation node / API in your graph.
- *Optional, for the LLM path:* an LLM node such as Ollama (e.g. Qwen3-VL or a Mistral/Llama model) wired to the **Prompt Assembler**.
- *Optional, for palette extraction:* `scikit-learn` and `Pillow` (used to pull dominant colors out of an image).

<!-- IMAGE: nodes showing up in the ComfyUI add-node menu under IdeogramPoser -->

---

## The Nodes

> Eleven nodes ship in this pack. Below is what each one does and the settings that matter most.

### 🧍 Ideogram Pose Editor
*The interactive 3D editor — your starting point.* Pose a mannequin in a real 3D scene, frame it with a camera, and place box "props," then export everything downstream.

**Outputs:** `pose_keypoints` (2D-projected pose), `object_bboxes` (your prop boxes), `control_images` (depth / pose maps).

**Panel sections that matter:**
- **Camera + Cinematography** — this is the heart of it. The **focal length** slider changes the live FOV (wide → compressed), and what you see is what feeds the prompt. **DoF switch** (Auto / Bokeh / Deep) controls background blur — *Auto* scales blur with focal length, *Bokeh* forces shallow, *Deep* forces sharp. **Lens type** sets character (clean / anamorphic / vintage). **Height presets** (Eye / Low / High / Top) orbit the camera to standard shot heights.
- **Body Parameters** — proportion sliders (bone thickness, head size, etc.). *Select a figure in the scene first* — these edit the selected figure, so the panel shows a hint until you pick one.
- **Objects** — add box proxies for held items / props / backdrop regions, each with a text label.
- **Output Size** — canvas dimensions. Snaps to **multiples of 16** (Ideogram's constraint), 256–2048 per side.
- **Control Maps / Frames** — capture depth/pose control images and multi-frame setups.

<!-- IMAGE: the editor with the Camera/Cinematography panel open -->

### 🧩 Keypoints → Ideogram Context  (`PoseToIdeogramContext`)
*The core builder.* Converts the posed keypoints + live camera into an Ideogram JSON skeleton (labelled bbox regions) and a `detection_context` text block.

**Key settings:**
- **subject_selection** — which figure is the "hero" when several are in frame.
- **auto_cinematography** *(default on)* — reads the live editor camera and writes a CINEMATOGRAPHY block + a `Photo:` line (shot size, angle, focal feel, DoF) into the context automatically.
- **background_plane** *(default on)* — inserts a full-frame background element so the empty margins are *claimed*. This is what prevents Ideogram from duplicating your subject to fill blank space. **Turn it off for clean cutouts; keep it on for full scenes.**
- **focus_distance_ratio** *(default 0.7)* — sets the foreground focal point used for "Focus:" guidance.
- **background_description** — **put your scene / setting here**, not in the character prompt (see "Separation of concerns" below).
- Per-joint include toggles and **head_bbox_scale** for fine control over what gets boxed.

<!-- IMAGE: before/after showing background_plane on vs off (duplicate-figure fix) -->

### 📝 Ideogram Template Filler (no LLM)  (`IdeogramTemplateFiller`)
*Deterministic, no model needed.* Fills the `[DESCRIBE: …]` placeholders and builds the `high_level_description` / `style_description` (including the `photo` field from your cinematography). The fastest, most repeatable path.

**Key inputs:** the `ideogram_json` from the context node, plus your character / appearance prompt.

### ✍️ Ideogram Desc Filler  (`IdeogramDescFiller`)
*Pre-LLM partial fill.* Fill in some `[DESCRIBE: …]` fields by hand and leave others blank. Blank fields keep their placeholder for the LLM to write; filled fields override (or prepend to) that placeholder.

### 🤖 Ideogram Prompt Assembler  (`IdeogramPromptAssembler`)
*The LLM path.* Builds the two strings an LLM node needs — a `system_prompt` and a user prompt — from the pose context plus your character design. Wire the outputs into an LLM node (e.g. Ollama) and feed the result back into the JSON.

### 🎨 Ideogram Palette Studio (UI)  (`IdeogramPaletteStudio`)
*Interactive color builder.* Build a palette by hand, load cinema presets or your saved palettes, or **extract colors from an image** (upload, or wire a Load Image).

**Key settings:**
- **use_first N** — only the first N colors are sent; any extras are flagged (red outline) and held back, so you can keep a big swatch set but ship a tight one.
- **grade note** — free-text color-grade description that rides along into the style.
- Caps to be aware of: **16 colors overall, 5 per element.**

<!-- IMAGE: Palette Studio with an extracted palette + use_first highlight -->

### 🎨 Ideogram Palette Apply  (`IdeogramPaletteApply`)
*Bakes a palette + grade text into the JSON.* 

**Key setting:** **apply_to** — *whole image*, *figure only*, or *background only*, so you can grade the subject and the environment independently.

### 🧰 Ideogram Object Context  (`IdeogramObjectContext`)
*Makes props feel held, not floating.* Turns your 3D object boxes into a natural-language OBJECT CONTEXT block — e.g. *"the figure is holding the glowing sword in their right hand"* — so the LLM writes the contact into the scene instead of just seeing a labelled box.

### 📦 Ideogram Object Merger  (`IdeogramObjectMerger`)
*Folds prop boxes into the layout.* Adds your object boxes to the Ideogram JSON as additional `obj` bbox elements (held items, props, backdrop regions), each with its label and position locked.

### 🔲 Ideogram BBox Visualizer  (`IdeogramBBoxVisualizer`)
*Preview / sanity check.* Draws the labelled bbox overlay on an image so you can see exactly where each element is being placed. A self-contained preview path (a clean replacement for KJ's preview).

<!-- IMAGE: an image with the red labelled bbox overlay -->

### ✅ Ideogram VL Pose Verifier  (`IdeogramVLPoseVerifier`)
*Optional QA.* Cross-checks the pack's numerically-computed joint-angle descriptions against an independent visual read of a clean mannequin render, using a vision-capable LLM (e.g. Qwen3-VL). Catches cases where the math and the picture disagree.

---

## Concepts & tips worth knowing

- **Bbox format:** Ideogram regions are `[y_min, x_min, y_max, x_max]` on a **0–1000** grid (top-left origin). The pack handles this for you, but it helps to know when reading the JSON.
- **Resolution:** sizes snap to **multiples of 16**, 256–2048 per side.
- **Cinematography is camera-driven:** focal length, height, distance, and aspect all come from the *live* editor camera — what you frame is what gets described. You don't hand-type shot data.
- **DoF is the one optical effect added as text:** background blur is described in the prompt and scales with focal length (wide = deep, long = melted) unless you force Bokeh/Deep.
- **Separation of concerns:** put the **character / costume in the appearance prompt**, and the **scene / setting in `background_description`**. Mixing them is the most common cause of muddy results.
- **Background plane on/off:** **on** for scenes (stops the subject duplicating into empty margins), **off** for clean cutouts.
- **What Ideogram fights:** fisheye and hard Dutch tilt — removed from the UI for the reason explained up top.

---

## Known limitations

- Precise placement of small elements and exact joint angles are honored loosely.
- Output varies run-to-run; this is the nature of coaxing structure into a model that wasn't built for it.
- The LLM path depends on whatever model you wire in — quality and prompt-following will track that model.

---

## 🙏 Credits & thanks

The 3D editor at the heart of this pack is built on the excellent **ComfyUI_3dPoseEditor by hinablue**. Huge thanks to the original creator — none of the posing experience would exist without that foundation.

- Original project: **[ComfyUI_3dPoseEditor — hinablue](LINK_HERE)** <!-- ← add the repo link here -->

If you use this pack, please go star and support the original work too.

---

## License

<!-- Add your license here (e.g. MIT / Apache-2.0). Note: please keep the original ComfyUI_3dPoseEditor license/attribution intact for the editor portion. -->

---

*This pack is a work in progress and openly experimental — feedback and revisions welcome.*
