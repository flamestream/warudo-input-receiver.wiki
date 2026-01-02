This guide will walk you through creating interactive controller prop animations and finger animations for Warudo using Unity and uMotion Pro.

## Prerequisites

- **Unity Editor** (with Warudo SDK project)
- **uMotion Pro** - Animation editor plugin for Unity
- **FS Controller Toolbox** - Unity Editor tools (provided in this project)
- **Prop Prefab** named Prop.prefab
- **Humanoid Character Prefab**

## Project Setup

1. Open your Warudo SDK Unity project
2. Import the **uMotion Pro** package from the Asset Store
3. Copy the `FS Controller Toolbox` folder to your project's `Assets/` directory

## Part 1: Prop Setup with Animator

The prop setup involves creating an Animator component with multiple **additive animation layers**, each controlling a different button or input on the controller.

> [!NOTE]
> Before starting, ensure your `Prop.prefab` contains a rigged 3D model with bones for the hands/fingers that will be animated. The prefab should already exist in your project.

### Step 1: Set Up the Animator Component

1. Select your `Prop.prefab` in the Project pane
2. Add an **Animator** component to the root GameObject
3. Create a new **Animator Controller** asset (e.g., `anim-controller.controller`)
4. Assign the Animator Controller to the Animator component

### Step 2: Create Additive Animation Layers

For each interactive element on your controller, create a separate additive layer:

1. Open the Animator Controller
2. For each button/input (e.g., A, B, X, Y, D-Pad directions, triggers, sticks):
   - Click the **+** button in the Layers panel
   - Name the layer (e.g., "A", "B", "X", "Y", "ZL", "ZR", "D1", "D2", etc.)
   - Set the **Blending** mode to **Additive**

> [!NOTE]
> Each layer's weight will be controlled at runtime by Warudo. A weight of 0 means the button is not pressed (animation inactive), and a weight of 1 means the button is fully pressed (animation fully applied).

> 🖼️ **Image placeholder**: Animator Controller with multiple additive layers

## Part 2: Finger Animation Creation

### Step 1: Load the uMotion Project

1. Open the **uMotion Clip Editor**
2. Navigate to File → Open Project
3. Load `FS Controller Toolbox/umotion-normalized-project.asset`

> 📹 **Video placeholder**: Opening the uMotion project

### Step 2: Set Up Scene for Animation Editing

To edit animations in uMotion, you need to set up a humanoid character holding the prop:

1. Drag your **Humanoid Character Prefab** into the scene
2. Attach the **Prop.prefab** to the character's hand (as a child of the hand bone)
3. Open the **uMotion Pose Editor** window (Window → uMotion → Pose Editor)
4. In the Pose Editor, find the **"Select a GameObject to animate"** field at the top
5. Drag the **character's root GameObject** from the Scene Hierarchy into this text field

> [!IMPORTANT]
> You're animating the character's fingers/hands, not the prop itself. The prop provides the context for where the fingers should be positioned.

> 🖼️ **Image placeholder**: uMotion Pose Editor with the GameObject selection field highlighted

Once selected:
- The Pose Editor will display the bone hierarchy
- You can now select and manipulate bones
- The Clip Editor will show the timeline and keyframes

> 🖼️ **Image placeholder**: uMotion Pose Editor showing controller bone hierarchy

### Step 3: Edit Animation Clips

1. In the **uMotion Clip Editor**, browse through the available clips (left panel)
2. Select a clip to edit (e.g., "SWPro Btn A Hover.anim")
3. Use the timeline to navigate to the frame you want to edit
4. Select finger/hand bones in the Pose Editor or Scene view
5. Use the transform tools to pose the fingers (rotate joints to create the desired hand position)
6. Press `M` to create a keyframe for the selected bones at the current timeline position

> [!TIP]
> Select multiple bones at once (Ctrl+Click) to pose multiple fingers together, then press `M` to keyframe them all.

> [!WARNING]
> - Animations must have a minimum of 2 frames.
> - Finger movements must stay within humanoid muscle limits. uMotion does not restrict bone rotations during editing, but will clamp values to valid ranges when exporting. If fingers appear to "snap" or behave unexpectedly in Warudo, the animation may have exceeded humanoid limits.

> 📹 **Video placeholder**: Demonstrating finger posing in uMotion

### Step 4: Export Animation Clips

1. After editing, click the **Export** button in the uMotion Clip Editor
2. Clips will be exported to the folder configured in uMotion's export settings
3. Verify the exported `.anim` files appear in your Unity Project pane
4. **Important**: Ensure the export folder matches the path defined in **FS Toolbox → Configure → Animation Clips Path**. If they don't match, either update the uMotion export path or move the files to the correct location.

### Step 5: Build Animation Mods for Warudo

1. **Generate mod assets** from your animation clips:
   - Go to **FS Toolbox → Generate Mod Assets From Animation Clips**
   - This creates Warudo-compatible asset files from your Unity animation clips

2. **Configure animation hierarchy** (defines which animations reference/build upon others):
   - Go to **FS Toolbox → Configure → Animation Reference Tree**
   - Set up parent-child relationships (e.g., "Press" animations reference "Hover" animations)

3. **Build and export** the animation mods:
   - Go to **FS Toolbox → Build Animation Mods...**
   - This packages everything and exports `.warudo` files to your configured export path

> 🖼️ **Image placeholder**: FS Toolbox build process window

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
> If the script is created for the first time, Unity needs to compile it. Run the tool again after compilation completes to finish the setup.

> 🖼️ **Image placeholder**: FS Toolbox → Setup Controller Prop menu

### Step 2: Configure and Export JSON Settings

1. **Build and test in Warudo**:
   - Build your prop mod (see Step 3 below)
   - Load your prop mod and animation mods into Warudo
   - Add the Input Receiver Asset to your scene
   - Configure signal definitions and test each button:
     - Verify prop animations play correctly
     - Verify finger animations trigger properly
     - Adjust transition timings if needed

2. **Export the configuration**:
   - In Warudo, navigate to **Input Receiver Asset → Signal Definition → Quick Setup → Definition from Prop Generator → Export Signal Definition**
   - This generates a JSON string containing all your animation mappings and settings

3. **Update the JSON file in Unity**:
   - Copy the exported JSON string
   - Paste it into the `anim-settings.json` file (next to your `Prop.prefab`) to replace the template content
   - Save the file

> [!NOTE]
> **Why these steps?** The JSON file embeds your animation configuration directly into the prop, so users won't need to manually configure button mappings when they use your prop.

### Step 3: Build the Prop Mod

After updating your `anim-settings.json` with the exported configuration:

1. In Unity, select your `Prop.prefab` in the Project pane
2. Go to **Warudo → Build Prop** (or the appropriate build menu in the Warudo SDK)
3. The prop will be exported as a `.warudo` file to your configured prop export path
4. Verify the prop mod file was created successfully

> [!NOTE]
> Props are packaged as `.warudo` mod files, just like animations. The prop mod includes the 3D model, Animator Controller, and the embedded `anim-settings.json` configuration.

## Part 4: Distribute Your Mods

To use your animated prop in Warudo, users need both:
- **The prop mod** (a `.warudo` file containing the 3D model, Animator Controller, and `anim-settings.json`)
- **The animation mods** (multiple `.warudo` files, one for each finger animation)

All of these files must be placed in Warudo's mods directory:
- Windows: `[Warudo Install]/Warudo_Data/StreamingAssets/[Props|Character Animations]`
- Or via Steam Workshop (automatic installation)

### Publishing to Steam Workshop

When publishing your prop to the Steam Workshop:
1. Bundle both the prop mod and all animation mods into a **single workshop item**
2. This ensures users automatically get all required files when they subscribe
3. Include clear instructions in the workshop description about how to use the Input Receiver Asset

### Alternative Distribution

If distributing outside the workshop:
- Provide all mod files in a single package
- Include installation instructions for placing files in Warudo's mods directory
- Specify that the FS Input Receiver plugin must be installed
