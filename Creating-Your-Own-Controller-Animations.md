This guide will walk you through creating interactive controller prop animations and finger animations for Warudo using Unity and UMotion Pro.

> [!NOTE]
> UMotion Pro is optional if you already have finger animations available. You may skip the animation creation workflow (Part 2, Steps 1-3) and proceed directly to Step 4 to copy your existing animation files.

## Prerequisites

- **Unity Editor** (with Warudo SDK project)
- **UMotion Pro** (optional) - Animation editor plugin for Unity
- **FS Controller Toolbox** - Unity Editor tools (available at https://github.com/flamestream/warudo-input-receiver/releases/latest)
- **Prop Prefab** named Prop.prefab
- **Prop Animation Clips** - Individual animation clips for each moving component of the prop (buttons, sticks, triggers)
- **Humanoid Character Prefab**
- **Character Neutral Pose Animation** - Animation clip showing the character holding the prop in a neutral position


> [!TIP]
> There is a demo Prop project with animations that can be referred to at https://github.com/flamestream/warudo-input-receiver/releases/latest

## Project Setup

1. Open your Warudo SDK Unity project
2. If creating finger animations from scratch, import the **UMotion Pro** package from the Asset Store
3. Copy the `FS Controller Toolbox` folder to your project's `Assets/` directory

## Part 1: Prop Setup with Animator

The prop setup involves creating an Animator component with multiple **additive animation layers**, each controlling a different interactive element on the controller (such as buttons, sticks, or triggers).

> [!NOTE]
> The `Prop.prefab` should contain your controller's 3D model (the physical controller object). The finger/hand bones you'll be animating are part of the humanoid character rig, not the prop itself. Ensure both assets are ready in your project before proceeding.

### Step 1: Set Up the Animator Component

1. Select your `Prop.prefab` in the Project pane
2. Add an **Animator** component to the root GameObject
3. Create a new **Animator Controller** asset (e.g., `anim-controller.controller`)
4. Assign the Animator Controller to the Animator component

### Step 2: Create Additive Animation Layers

For each interactive element on your controller, create a separate additive layer:

1. Open the Animator Controller
2. For each prop animation clip:
   - Click the **+** button in the Layers panel
   - Name the layer to match the button/input (e.g., "A", "B", "X", "Y", "ZL", "ZR", "D1", "D2", etc.)
   - Set the **Blending** mode to **Additive**
   - Create a state using the animation clip by dragging the `.anim` file from the Project pane into the state machine

> [!IMPORTANT]
> Layer name chosen is important, as Warudo uses these names to control the corresponding animations at runtime.

> [!NOTE]
> Each layer's weight will be controlled at runtime by Warudo. A weight of 0 means the button is not pressed (animation inactive), and a weight of 1 means the button is fully pressed (animation fully applied).

<p align="center"><img src="https://github.com/user-attachments/assets/176a3001-0043-4a5a-b911-f8c8f548076d" width="600" /></p>

## Part 2: Finger Animation Creation

This section demonstrates using UMotion to create finger animations in Unity. If finger animations are already available, you may skip to Step 4 and copy them directly to the designated folder.

### Step 1: Load the UMotion Project

1. Open the **UMotion Clip Editor** (Window → UMotion Editor → Clip Editor)
2. Navigate to File → Open Project
3. Load `FS Controller Toolbox/umotion-normalized-project.asset`

<p align="center"><img src="https://github.com/user-attachments/assets/dfbd1851-9b66-46ed-8e07-7e2a6013b41d" width="600" /></p>

### Step 2: Set Up Scene for Animation Editing

To edit animations in UMotion, you need to set up a humanoid character holding the prop:

1. Drag your **Humanoid Character Prefab** into the scene
2. Apply the neutral holding pose to the character:
   - Drag your **Character Neutral Pose Animation** clip onto the character in the Scene Hierarchy
   - Unity will automatically create an Animator component and a corresponding `.controller` file
   - Open the Animation window (Window → Animation → Animation)
   - Verify the neutral pose animation is applied to the character
   - Enable preview mode by clicking the **Preview** button
   - If the Preview button is greyed out, ensure:
     - The character GameObject is selected in the Scene Hierarchy
     - The Animator Controller file is selected in the Project pane
3. Place the **Prop.prefab** into the scene
4. Position the prop at the character's hands to match the neutral holding pose:
   - Use the Transform tools to align the prop with the character's grip
   - Adjust positioning until the prop sits naturally in the character's hands
5. Open the **UMotion Pose Editor** window (Window → UMotion Editor → Pose Editor)
6. In the Pose Editor, locate the **"Select a GameObject to animate"** field at the top
7. Drag the **character's root GameObject** from the Scene Hierarchy into this field

> [!IMPORTANT]
> You are animating the character's finger and hand bones, not the prop. The prop serves as a visual reference for hand positioning during animation creation.

> [!TIP]
> Save your Unity scene at this point to preserve your setup. This allows you to quickly resume work if the scene resets during operations such as mod building.

<p align="center"><img src="https://github.com/user-attachments/assets/dd5d81af-e5f7-4f54-830d-de5430c1daed" width="600" /></p>

Once the character is selected:
- The Pose Editor will display the bone hierarchy
- You can now select and manipulate bones
- The Clip Editor will show the timeline and keyframes

<p align="center"><img src="https://github.com/user-attachments/assets/d33de4f0-6c33-4ab1-a515-0d698016373b" width="600" /></p>

### Step 3: Edit Animation Clips

1. In the **UMotion Clip Editor**, browse through the available clips (left panel)
2. Select a clip to edit (e.g., "SWPro Base (Hold Controller).anim")
3. Use the timeline to navigate to the frame you want to edit
4. Select finger/hand bones in the Pose Editor or Scene view
5. Use the transform tools to pose the fingers (rotate joints to create the desired hand position)
6. Press `M` to create a keyframe for the selected bones at the current timeline position

> [!WARNING]
> - Animations must have a minimum of 2 frames.
> - Finger movements must stay within humanoid muscle limits. UMotion does not restrict bone rotations during editing, but will clamp values to valid ranges when exporting.

> [!TIP]
> To verify your animation will export accurately when mapped to muscle ranges, export it and then re-import it. If the imported clip matches the original exactly, it's valid.

> [!TIP]
> Controller prop animations only play during Play mode, which is incompatible with UMotion. To preview different button states while animating, use Unity's Timeline feature to scrub through the prop's animation states by dragging the playhead across the timeline.

<p align="center"><img src="https://github.com/user-attachments/assets/f0f4c212-2463-4e79-9379-27bbf784026b" width="600" /></p>


### Step 4: Export Animation Clips

1. Ensure the export folder in UMotion matches the **Animation Clips Path** defined in **FS Toolbox → Configure**
2. In the UMotion Clip Editor, go to **File → Export → All Clips**

<p align="center"><img src="https://github.com/user-attachments/assets/a798b22d-3568-495c-8c3a-4ab90687a36a" width="600" /></p>


### Step 5: Build Animation Mods for Warudo

1. **Prepare the neutral pose animation**:
   - Copy your **Character Neutral Pose Animation** clip to the **Animation Clips Path** folder (configured in **FS Toolbox → Configure**)
   - This ensures the base pose is included and referenced when building animation mods

2. **Configure animation hierarchy** (defines which animations reference/build upon others):
   - Go to **FS Toolbox → Configure → Animation Reference Tree**
   - Set up parent-child relationships (e.g., "Press" animations reference "Hover" animations)

3. **Generate mod assets** from your animation clips:
   - Go to **FS Toolbox → Generate Mod Assets From Animation Clips**
   - This creates project folders for each animation mod

> [!NOTE]
> Re-run **Generate Mod Assets From Animation Clips** whenever you export new or updated animation clips from UMotion to ensure all changes are included in the build.

4. **Build and export** the animation mods:
   - Go to **FS Toolbox → Build Animation Mods...**
   - The tool will automatically create additive animations by combining each animation with its reference animation
   - Packages everything and exports `.warudo` files to your configured export path
   - Your UMotion project remains untouched

<p align="center"><img src="https://github.com/user-attachments/assets/54dc22bc-37e8-4e2e-83ce-ba9ba42fb1ff" width="600" /></p>

## Part 3: Link Animations to Your Prop

This step connects your prop animations with the finger animations you created, generating configuration that tells the Input Receiver how to trigger them.

### Step 1: Run Setup Controller Prop

1. In Unity, select your `Prop.prefab` in the Project pane
2. Go to **FS Toolbox → Setup Controller Prop**
3. The tool will automatically:
   - Generate a custom `AnimSettingsReader.cs` script with a unique namespace (if not already present)
   - Create an `anim-settings.json` template file based on your Animator Controller layers
   - Add the AnimSettingsReader component to your prefab
   - Link the JSON file to the component

> [!NOTE]
> When running the setup for the first time, a dialog will appear asking you to run it a second time after script compilation completes.

<p align="center"><img src="https://github.com/user-attachments/assets/12f5afb2-eda9-4b71-aab2-39a874518dd8" width="300" /> <img src="https://github.com/user-attachments/assets/51d3dd5c-df8a-4ca2-a269-2cf71beeacb0" width="300" /></p>

### Step 2: Configure and Export JSON Settings

The `anim-settings.json` file can store pre-configured Signal Definition data, allowing end users to load your prop with all button mappings already set up.

**Workflow Overview:** This is an iterative process where you'll build the prop, test it in Warudo, refine the configuration, then rebuild.

1. **Initial prop build**:
   - Build your prop mod using the template JSON (see Step 3 for build instructions)
   - Load the prop mod and animation mods into Warudo
   - Add the Input Receiver Asset to your scene

2. **Configure and test**:
   - Set up signal definitions for each button/input
   - Test each button to verify:
     - Prop animations blend correctly
     - Finger animations trigger at appropriate times
     - Transition timings feel responsive
   - Make adjustments as needed

3. **Export the configuration**:
   - Navigate to **Input Receiver Asset → Signal Definition → Quick Setup → Definition from Prop Generator → Export Signal Definition**
   - Copy the generated JSON string

4. **Update and rebuild**:
   - Return to Unity and paste the JSON into the `anim-settings.json` file (located next to your `Prop.prefab`)
   - Replace the entire template content with your exported configuration
   - Save the file and rebuild the prop mod (Step 3)

<p align="center"><img src="https://github.com/user-attachments/assets/a118426d-4099-4276-a28b-24f9c15eb33a" width="400" /></p>

### Step 3: Build the Prop Mod

Build the prop whenever you create it for the first time or after updating the `anim-settings.json` configuration:

1. Select your `Prop.prefab` in the Unity Project pane
2. Navigate to **Warudo → Build Prop** (or use the build menu provided by the Warudo SDK)
3. The build process will export a `.warudo` file to your configured export path
4. Confirm the build completed successfully by checking the output directory

> [!NOTE]
> Props are packaged as `.warudo` mod files, just like animations. The prop mod includes the 3D model, Animator Controller, and the embedded `anim-settings.json` configuration.

## Part 4: Distribute Your Mods

A complete animated prop package requires the following components:
- **Prop mod** (`.warudo` file): Contains the 3D model, Animator Controller, and `anim-settings.json` configuration
- **Animation mods** (multiple `.warudo` files): One file per finger animation

**Installation locations:**
- Prop mod: `[Warudo Install]/Warudo_Data/StreamingAssets/Props/`
- Animation mods: `[Warudo Install]/Warudo_Data/StreamingAssets/CharacterAnimations/`
- Steam Workshop: Automatic installation when users subscribe

> [!WARNING]
> Ensure that all animations referenced in the signal definitions are bundled. If any are missing, no animations will work.

### Publishing to Steam Workshop

Recommended approach for distribution:

1. Create a single workshop item containing both the prop mod and all associated animation mods
2. This bundled approach ensures users receive all required files upon subscription
3. In the workshop item description:
   - Clearly indicate that the FS Input Receiver plugin is required
   - Provide setup instructions for configuring the Input Receiver Asset
   - List all included animations and their functions

> [!WARNING]
> When bundling animations with the prop for Steam Workshop distribution, you must update the animation resource paths in the `anim-settings.json` file:
>
> - Change from: `character-animation://data/CharacterAnimations/**`
> - Change to: `character-animation://workshop/WORKSHOP_ID/CharacterAnimations/**`
>
> Replace `WORKSHOP_ID` with your actual Steam Workshop item ID. You may need to create the workshop item first to obtain this ID before finalizing the configuration.

### Alternative Distribution

For distribution outside the Steam Workshop:

1. **Package structure:**
   - Organize all mod files in a clearly labeled archive
   - Include separate folders for prop and animation files
   - Provide a README with version information

2. **Installation instructions:**
   - Document the exact file paths for manual installation
   - List the FS Input Receiver plugin as a prerequisite
   - Include troubleshooting steps for common issues

3. **Dependencies:**
   - Clearly state that the FS Input Receiver plugin must be installed
   - Provide links to obtain the plugin
