<p align="center"><img src="docs/banner.png" alt="Sinewly banner" width="100%"></p>

<h1 align="center">Sinewly</h1>

<p align="center"><b>Sinewly Rig: one-click auto-rigging for characters right inside Blender.</b><br>
A Blender auto rig add-on that turns a static character mesh into an animation-ready rig: drop bone placement guides, generate a humanoid or quadruped rig in one click, get automatic weight painting, switch IK/FK on the fly and export a clean skeleton to game engines.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Sinewly">
<img src="docs/badges/rig.svg" alt="Rig types: humanoid and quadruped">
<img src="docs/badges/ikfk.svg" alt="IK/FK switch and snap">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-sinewly-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-rig">First rig</a> ·
<a href="#panel-reference">Panel reference</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `sinewly.zip` from [Releases](../../releases/latest). Keep it as a ZIP, there is no need to unzip it.
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP, enable **Sinewly**, then open **3D Viewport → N → Sinewly**.
4. Select your character mesh, choose a template under **Body Guides** (**Humanoid** or **Quadruped**) and click **Add Guides**. Drag the joint markers onto the shoulders, elbows, knees and so on, or press **Snap Guides to Mesh**.
5. Click **Generate Rig**, then **Bind with Auto Weights**. Your character is ready to pose, with IK/FK switching and colour-coded control shapes.

The release bundle targets Windows x64 with Blender 4.2 or later. Sinewly never edits your mesh topology: it adds an armature, vertex groups and an Armature modifier, and **Unbind** returns the mesh to its original state at any time.

---

## What Sinewly does

Character rigging is the step that stands between a finished model and the first frame of animation. Doing it by hand means placing dozens of bones, naming them, setting up inverse kinematics, building control shapes, painting weights joint by joint and then fixing all of it once more for export. For a single character this can take a full day; for a cast of characters it becomes a project of its own.

Sinewly is a Blender rigging add-on that compresses that work into a short, repeatable auto-rig routine:

- **Guide** the rig with bone placement markers that snap to the volume of your mesh, mirrored left to right.
- **Generate** a complete humanoid or quadruped rig in one click: deform skeleton, mechanism bones, IK chains, pole targets and control shapes.
- **Bind** the mesh with automatic weight painting that combines bone heat with a voxel fallback, so closed and open meshes both get smooth skin weights.
- **Animate** with IK/FK switching and seamless snapping on every limb, plus rig layers that hide what you are not working on.
- **Export** a clean deform-only skeleton to game engines with predictable bone names, a bone budget check and baked animation.

Everything lives in one sidebar tab in the 3D Viewport, so character rigging in Blender stops being a chore of menus and becomes a few deliberate clicks.

### Who it is for

- **Indie game developers** who need many characters rigged the same way, with skeletons that import cleanly into a game engine.
- **Animators** who want a dependable rig with IK/FK switching and readable controls without building it themselves.
- **3D artists and sculptors** who want to pose and present their characters without learning deep rigging theory.
- **Students and teachers** who want to see how a production-style rig is organised: deform, mechanism and control layers side by side.
- **Small studios** that want a consistent rig standard across humanoid and quadruped characters.

---

## Features

### Body Guides (bone placement)
- Humanoid and Quadruped templates, plus **Humanoid (no fingers)** and **Quadruped (with tail)** variants.
- Joint markers drawn over the mesh with connecting guide lines, so the future skeleton is visible before a single bone exists.
- **Snap Guides to Mesh** centres every marker inside the limb cross-section; **X-Mirror** keeps both sides symmetrical.
- Per-guide spine, neck and tail segment counts; finger count from 0 to 5.
- Guides are saved with the file, so you can come back and regenerate the rig later.

### One-click rig generation
- **Generate Rig** builds a complete armature from the guides: deform bones, mechanism bones, IK chains with pole targets and FK chains.
- Clean, predictable bone names (`upper_arm.L`, `thigh.R`, `spine.001`) and correct bone roll on every limb.
- A **Last Build** report with bone counts, mirrored pairs, IK chains and build time.
- **Regenerate** keeps your existing animation as long as bone names stay the same.

### Automatic weight painting
- **Bind with Auto Weights** uses bone heat first and falls back to voxel-based weights when the mesh has holes, overlaps or separate parts.
- Weight smoothing, normalisation and a limit on influences per vertex (4 by default, which most game engines expect).
- A per-bone weight heatmap in the viewport, a list of empty or zero-weight groups and a one-click **Fix Empty Groups**.
- Weight transfer from one character to another with the same rig, ideal for clothing and alternate outfits.

### IK/FK switching
- Every arm and leg has an IK/FK slider from 0 to 1, so you can blend between both modes.
- **Snap IK → FK** and **Snap FK → IK** match the pose before you switch, so the limb never jumps.
- Pole targets for elbows and knees, foot roll and heel pivot controls, and optional stretchy IK.
- Hand and foot space switching: world, root, chest or hips.

### Control shapes
- A library of control shapes: circle, square, cube, sphere, arrows, diamond, gear and foot plate.
- Colour sets for left, right and centre controls, so sides are readable at a glance (warm for left, cool for right, gold for centre).
- Size, line thickness and offset per control, and **Apply to Selected** for quick edits.
- Controls are custom bone shapes, so they never render and never export.

### Quadruped rigging
- Four-legged template with spine, neck, head, jaw, ears and a tail chain of up to 12 segments.
- Front and back leg IK with paw roll, and a spine that bends evenly with a single control.
- The same auto weights, control shapes and export workflow as the humanoid rig.

### Rig layers and picker
- Layer buttons for Torso, Arms, Legs, Fingers, Face, Tweak and Root, each with a visibility toggle.
- **Select Mirror**, **Select Chain** and a reset-to-rest pose button for each layer.

### Game engine export
- Export presets for a **Generic game engine**, **Mobile (75 bones max)** and **Humanoid retarget naming**.
- **Deform bones only**: mechanism and control bones are stripped, leaving a single clean hierarchy under one root.
- Bake IK and constraints to keyframes, apply scale, Y-up or Z-up axis and frame range.
- A validation checklist before export: bone budget, single root, no scale on bones, weights normalised, influences per vertex within limit.

---

## Screenshots

**1. Body Guides.** Joint markers and guide lines placed over a character mesh, with the template, symmetry and snapping options in the sidebar.

![Body Guides](docs/01-body-guides.png)

**2. Generated rig.** A full humanoid auto-rig: deform bones, IK/FK controls and colour-coded control shapes, with the Last Build report.

![Generated rig](docs/02-generated-rig.png)

**3. Automatic weight painting.** Heatmaps for the upper arm and thigh after **Bind with Auto Weights**, with influence limits and the per-bone result list.

![Automatic weights](docs/03-auto-weights.png)

**4. IK/FK switching.** Arm in IK mode with a pole target, the IK/FK sliders and snap buttons for every limb.

![IK/FK switching](docs/04-ik-fk-switch.png)

**5. Quadruped rig.** The four-legged template with tail chain, paw controls and leg IK on a walking pose.

![Quadruped rig](docs/05-quadruped-rig.png)

**6. Control shapes.** Shape library, colour sets per side and size controls for the selected bones.

![Control shapes](docs/06-control-shapes.png)

**7. Game export.** The export dialog with a game engine preset, deform-only skeleton and the validation checklist.

![Game export](docs/07-game-export.png)

---

## Your first rig

A complete walkthrough with a standard humanoid character:

1. **Prepare the mesh.** Apply scale (**Ctrl A → Scale**), face the character along **-Y**, feet on the ground. An A-pose or T-pose works best; Sinewly reads both.
2. **Add guides.** In **Sinewly → Body Guides**, choose **Humanoid**, set **Fingers** to `0` for a quick test and click **Add Guides**. Markers appear at the hips, spine, chest, neck, head, shoulders, elbows, wrists, knees, ankles and toes.
3. **Place the joints.** Turn on **X-Mirror**, click **Snap Guides to Mesh** and adjust any marker that needs it. Elbows and knees should sit slightly towards the back and front of the limb respectively, which gives the IK chain a clean bend.
4. **Generate the rig.** Click **Generate Rig**. The **Last Build** box reports 21 deform bones, 19 controls and the build time. The guides are hidden but kept in the file.
5. **Bind the mesh.** Click **Bind with Auto Weights**. Leave **Max influences** at `4` if the character is going to a game engine. Open **Weight Check** to see the heatmap for any bone.
6. **Pose and animate.** Use the gold centre controls for the torso, warm controls for the left side and cool controls for the right. Switch an arm to IK with the slider and use **Snap FK → IK** first, so the pose stays exactly where it is.
7. **Export.** Open **Game Export**, choose **Generic game engine**, keep **Deform bones only** and **Bake constraints** enabled, run **Validate** and export.

For a quadruped, choose the **Quadruped** template in step 2; the rest of the workflow is the same.

---

## Panel reference

**Body Guides**
| Setting | What it does |
|---|---|
| Template | Humanoid, Humanoid (no fingers), Quadruped or Quadruped (with tail). |
| Spine segments | Number of spine bones between hips and chest (2 to 6). |
| Fingers | Number of fingers per hand (0 to 5). |
| Tail segments | Tail chain length for quadrupeds (0 to 12). |
| X-Mirror | Moves the opposite marker when you move one side. |
| Snap Guides to Mesh | Centres markers inside the mesh volume. |

**Rig Build**
| Setting | What it does |
|---|---|
| Rig type | Game (lighter, fewer helper bones) or Animation (more tweak controls). |
| Limb IK | Builds IK chains with pole targets on arms and legs. |
| Stretchy IK | Allows limbs to stretch past their rest length. |
| Foot roll | Adds heel, toe and ball pivots to the foot control. |
| Control size | Global scale for all control shapes. |

**Skin Weights**
| Setting | What it does |
|---|---|
| Method | Bone Heat, Voxel or Bone Heat + Voxel fallback (default). |
| Smooth | Number of smoothing passes after binding. |
| Max influences | Limits bones per vertex (1 to 8, default 4). |
| Normalize | Makes all weights on a vertex add up to 1. |
| Heatmap bone | Shows weights of one bone in the viewport. |

**IK / FK**
| Setting | What it does |
|---|---|
| IK/FK slider | Blends each limb between FK (0) and IK (1). |
| Snap IK → FK / FK → IK | Matches the pose before switching. |
| Pole | Shows or hides elbow and knee pole targets. |
| Space | Parent space for hands and feet: World, Root, Chest or Hips. |

**Game Export**
| Setting | What it does |
|---|---|
| Preset | Generic game engine, Mobile (75 bones max) or Humanoid retarget naming. |
| Deform bones only | Removes mechanism and control bones from the exported skeleton. |
| Bake constraints | Bakes IK and constraints into keyframes. |
| Axis | Y-up or Z-up. |
| Validate | Runs the pre-export checklist. |

---

## FAQ

**Does Sinewly change my mesh?**
No. It adds an armature, vertex groups and an Armature modifier. **Unbind** removes all three and leaves the mesh exactly as it was.

**My character has separate parts (eyes, armour, hair). Will auto weights work?**
Yes. Bone heat often fails on separate or overlapping parts, which is why the default method falls back to voxel weights for those pieces. You can also bind accessories to a single bone with **Bind to Bone**.

**Can I use it for creatures that are not humanoid or four-legged?**
Start from the closest template and delete or add guides. Spine, neck and tail chains accept any number of segments.

**What happens to my animation if I regenerate the rig?**
Keyframes are stored on bone names. As long as you keep the same template and names, regenerating keeps the animation.

**Which game engines can use the exported rig?**
Any engine that imports a standard skeletal mesh. The export keeps a single root, deform bones only and up to 4 influences per vertex, which is what most engines expect.

**Does it work with Rig layers and bone collections in Blender 4.x?**
Yes. Rig layers are built on top of bone collections, so you can manage them in the standard Armature properties too.

**Can I rig several characters with the same settings?**
Save your settings as a **Rig Preset** and apply it to the next character; the guides keep their relative proportions.

---

## How it works inside

- **Guides.** Each template is a small graph of joints. Markers are stored as empties in a hidden collection with their template role, so the rig can be rebuilt at any time. **Snap Guides to Mesh** casts rays across the limb and places the joint at the middle of the cross-section.
- **Rig generation.** The generator creates three layers of bones: deform bones that move the mesh, mechanism bones that carry IK and FK chains, and control bones with custom shapes. Bone roll is calculated from the guide plane of each limb, which keeps elbows and knees bending the right way.
- **IK/FK.** Each limb has parallel IK and FK chains; the deform chain follows both through Copy Transforms constraints weighted by the IK/FK property. Snapping reads the world-space matrices of one chain and writes them to the other.
- **Skin weights.** Binding calls Blender's bone heat weighting per mesh island, detects groups that came out empty and fills them with a voxel-based solve. A final pass smooths, limits influences and normalises.
- **Export.** The exporter duplicates the armature, removes non-deform bones, re-parents the deform hierarchy under one root, bakes constraints to keyframes and runs the validation checklist before writing the file.

---

## Compatibility and limits

- Blender **4.2 or later**, installed from the ZIP with **Install from Disk**.
- Windows x64.
- Works on mesh characters; apply scale before adding guides for the most accurate placement.
- Very dense meshes (over 500,000 vertices) bind correctly, but auto weights take noticeably longer; consider binding a lower-resolution version and transferring weights.
- Facial rigging is limited to jaw, eyes and ears; shape-key based facial animation is not part of the auto-rig.

---

SEO keywords: blender auto rig addon, auto rigging blender, blender rigging addon, one click rig blender, humanoid rig blender, quadruped rig blender, automatic weight painting blender, ik fk switch blender, blender control shapes, rig export game engine, blender character rigging, blender extension rigging
