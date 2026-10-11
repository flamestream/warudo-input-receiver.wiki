> [!NOTE]
> This page is still a WORK IN PROGRESS

This guide walks you through setting up your Warudo character to emulate a desktop environment.

With this setup, your character will type on a 3D keyboard in real time, seamlessly glide their hand over to the touchpad when you move your cursor, and naturally return to typing rest when you stop moving your mouse.

---

# Prerequisites & Installation

Before starting, ensure you have the following installed:

1. **Warudo 0.15.1+**: Update Warudo to the latest version.
2. **FS Input Receiver Plugin**: Subscribe to the [Steam Workshop Item](https://steamcommunity.com/sharedfiles/filedetails/?id=3279857531).
3. **FS Input Device Emitter**: Download the latest release from the [Emitter Project Page](https://github.com/flamestream/input-device-emitter/releases/latest).
4. **Keyboard Desktop Pose and Hand Animations**: Subscribe to [the Steam Workshop Item](https://steamcommunity.com/sharedfiles/filedetails/?id=3817573521).

---

# Step 1: Running the Input Emitter

> [!NOTE]
> **Antivirus Notice**: Windows Defender or your AV may flag the emitter because this app uses low-level Win32 hooks to detect global key and mouse events. You may need to click "More Info" -> "Run Anyway" or add an exclusion.

The plugin does not capture physical Windows inputs directly; it listens to UDP packets broadcasted by **FS Input Device Emitter**.

1. Extract the downloaded zip to a folder.
2. Run `FsInputEmitter.exe`.
3. Select both **Pointer (Mouse & Pen)** and **Keyboard** tracking

<img width="653" height="299" alt="image" src="https://github.com/user-attachments/assets/9b665574-66ce-4e16-a3c4-fe52e8164433" />

---

# Step 2: Setting up the Keyboard

Add a new **🔥 FS Keyboard Receiver** asset to your scene (Under `Add Asset (+)` →  `🔥 FS Input`).

<img width="801" height="506" alt="image" src="https://github.com/user-attachments/assets/b48e994b-f830-4a7c-8a55-4ad1332fbef8" />

### 1. Initial Setup
1. In the asset inspector under **Basic Setup**, register your **Character**.
2. Under 🔰 Setup Character, set `Keyboard Neutral Pose` to `🔥 FS Generic KB !Base`
   - Any pose where the character looks like it's resting over keys is fine
3. Click `🔰 Setup from Character Pose`
   - This will record your hand positions to setup your keyboard

> [!TIP]
> Make sure motion or hand tracking is temporarily paused/off so your avatar remains still while recording the pose.

### 2. Creating your keyboard layout

Now that we have a neutral pose, we can add a keyboard layout around it. Let's generate one based on preset.

1. Navigate to `Floating Keys` > `Floating Key Layout` > Keys Layout Preset
2. Choose a **Layout Preset** of your choice (it doesn't need to be the one matching your physical keyboard)
3. Click `Apply Layout Preset`
4. Toggle `Floating Keys` > `Enable Floating Keys` on. A set of keys should appear near the hands 

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/1813a904-20cb-4d03-a3e9-98e18995f135" />

### 3. Adjust generated keyboard

The generated keyboard is likely to not be exactly where you want. So we'll need to adjust its location.

1. Navigate to `Floating Keys` > `Key Origins`
2. Use Visual Setup to adjust keyboard location and size, relative to the hands
   - Most keyboard layouts are bound to `Center Key Origin`
   - Adjusting rotation is typically not done at this level; A later step will instruct where to do that
3. `✅ Apply transforms` to save the state

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/28267599-ea3f-45a0-a48d-037a07d71712" />

The keyboard may be too flat for your setup, I personally prefer it to be slightly angled.
It's possible to position it around the world by editing the `⚓-🔥⌨️ Root` asset's transforms.
However, the new location will not be recorded once you toggle it on/off. To record it:

1. Navigate to `Basic Setup` > `Saved Data` > `Keyboard Rig Origin`
2. Use visual setup and apply transform when finished adjusting.

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/f7d38c1e-98d4-495b-923c-1607942be5fe" />

### 4. Moving the hand and fingers

You'll notice that when you enable the keyboard asset (both at Main Properties and Basic Setup) the keys light up when you're typing, but the hands are not moving. You'll need to define coordinates for each keys on the generated keyboard.
Thankfully, you don't need to do that yourself. They can be generated based on the keyboard layout defined earlier.

1. Navigate to `Finger & Hand Movement` > `Finger Movement Definitions` > `✨ Key Movement Generator`
2. Click `✨ Auto-Generate from Floating Keys`

Now this will move the hand where the keys are, but they're quite offset.
By defining where the bottom of the fingers are, the generator will provide better results

1. Navigate to `Finger & Hand Movement` > `Finger Animations`
2. Set animations to the corresponding `🔥 FS Generic KB` animations for the 10 fingers
   - This is optional, but typically wanted, as a finger animation will move the tip of the finger further
3. Navigate to `Finger & Hand Movement` > `Finger Movement Definitions` > `Key Movement Generator` > `Fingertip Offsets`
4. Enter Visual Setup. If you defined an index finger animation, it will lock into that animation
5. Move the visual anchor to the bottom of the tip of the index finger and apply the transform
   - For most cases, it's good enough to define just that finger, but you also have the ability to set up each of them individually
6. Click `✨ Auto-Generate from Floating Keys` once more

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/b75d669d-69b2-47bb-9138-b9166f39b945" />

> [!NOTE]
> You can adjust individual key positions following a generation if there is one you're very particular about

---

# Step 3: Setting up the Touchpad

Add a new **🔥 FS Pointer Receiver** asset to your scene (Under `Add Asset (+)` →  `🔥 FS Input`).

<img width="801" height="506" alt="image" src="https://github.com/user-attachments/assets/4e07b7ae-d9fd-455b-83e7-c9e68d1d0ccd" />

### 1. Initial Setup
1. Navigate to `Basic Setup`
2. Register your **Character** and main **Display**

### 2. Creating your touchpad surface

If you enable the asset and its basic setup, you'll notice a screen in front of the character. Moving your cursor would move the hand on it.
We want to adjust it so it behaves more like a touchpad.

1. Navigate to `Basic Setup` > `Screen Setup` > `Mapping Presets`
2. Set `Auto-Setup Mode` to `Flat Surface`
3. Click `Auto-Setup Screen Mapping`

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/3cdc7634-c599-4903-8032-f790a6c9e6d5" />

### 3. Adjust generated touchpad

The generated screen will be positioned at a better location but further refinement is wanted.
Also, we would want to to look more like a touchpad.

1. Navigate to `Basic Setup` > `Screen Setup` > `Initial Transform`
2. Enter Visual Setup
3. Adjust position, tilt and scale of the screen, then `✅ Apply Transform`
4. Navigate to `Basic Setup` > `Screen Setup` > `Appearance`
5. Set Render Mode to `Outline`
6. Adjust other properties such as Border thickness

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/cb4e9f62-170f-4ab4-89d5-41b45182837a" />

### 4. Fine-tuning the hand

The setup is visually ready, but the hand on the touchpad is a little strange, still. Let's adjust its behaviour.

1. Navigate to `Hand Movement` > `🖱️Mouse Mode`
2. Enter Visual Setup
3. Set an animation for the hovering hand
   - Warudo comes with an animation that looks good enough named `040_0410`
4. Move the anchor to position the hand so it hovers over the sphere
   - It may appear pretty big, you can adjust the size of the sphere by editing `Advanced` > `Origin Indicator Sphere` > `Radius Factor`
5. ✅ Apply Transform

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/e2a5fca4-271b-4fc4-8700-b8582f2e6465" />

6. Navigate to `Hand Movement` > `🖱️Mouse Mode` > Active State
7. Enable the state
8. Enter Visual Setup
9. Set an animation for the hovering hand
   - Warudo comes with an animation that looks good enough named `040_0372`
10. Move the anchor to position the hand so it hits the sphere
11. ✅ Apply Transform

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/9b7b0038-0086-4183-9635-fd91ef991cd9" />

---

# Step 4: Connecting the Multi-Input Coordinator

If you leave both the Keyboard Receiver and Pointer Receiver controlling hands independently, they will compete for ownership of the character's Right Hand IK. That's why you might have noticed that one of the hand never goes back on the keyboard anymore.

The **🔥 FS Multi-Input Coordinator** solves this by acting as an intelligent conductor: it arbitrates hand IK ownership smoothly and manages transition animations between devices.

Add a new *🔥 FS Multi-Input Coordinator** asset to your scene (Under `Add Asset (+)` →  `🔥 FS Input`).

<img width="801" height="506" alt="image" src="https://github.com/user-attachments/assets/44e25eec-f8b2-4dc7-9aaa-a187aca748ba" />

### 1. Initial Setup

1. Disable `🔥 FS Keyboard Receiver`
2. Disable `🔥 FS Pointer Receiver`
3. Navigate to `🔥 FS Multi-Input Coordinator` > `Basic Setup`
4. Register `Keyboard Receiver`
5. Register `Mouse Receiver`
6. Enable asset in `Main Properties`
7. Turn on `Enable Registered Assets`
8. Turn on `Enable Registered Asset Basic Setup`

---

# Step 5: Fine-Tuning

There are many ways to further adjust the setup. Here are a few common settings:

## Dynamic Hand Rotation

The hand is oriented the same way regardless of where it is on the display. This can lead to awkward wrist twist.
This can be fixed by simply enabling `Dynamic Rotation`.

https://github.com/user-attachments/assets/4d3a996c-cb55-4f80-904d-d38ec869a1b9

## Cursor Bounds

Users of multiple screens can find themselves with hand moving out of the touchpad bounds. There are options to handle how it behave out of bounds, such as clamping.

https://github.com/user-attachments/assets/e8e88790-f094-4c0d-9892-7a6457637502



