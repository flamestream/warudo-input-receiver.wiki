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

<!-- 📸 IMAGE PLACEHOLDER: Adding 🔥 FS Pointer Receiver in Warudo asset menu -->
> 📷 **Image Placeholder**: *Screenshot showing "🔥 FS Pointer Receiver" being selected and added in the Warudo Asset creation menu.*

### 1. Initial Setup
1. In the asset inspector under **Basic Setup**, register your **Character**.
2. Under **Active Hand Setup**, verify `Right Handed` is set according to which hand you use for your touchpad or mouse
   - Toggle it on for right-hand tracking, or off if you use your left hand

### 2. Creating your touchpad surface

Now that the character is assigned, we need a surface representing the touchpad. Just like the keyboard, we can automatically generate one placed naturally next to the keyboard:

1. Navigate to `Drawing Screen Setup` > `Screen Auto-Setup`
2. Set `Auto-Setup Mode` preset to `Flat Surface`
   - This automatically calculates a horizontal surface at your avatar's natural elbow height on their active hand side
3. Click `Auto-Setup Screen Mapping`
4. Toggle `Drawing Screen Setup` > `Show Screen on Enable` on. A procedural rectangular surface will appear on the desk

<!-- 📸 IMAGE PLACEHOLDER: Drawing Screen Auto-Setup with Flat Surface selected and procedural surface appearing on desk -->
> 📷 **Image Placeholder**: *Screenshot showing the Drawing Screen Setup section with the Flat Surface preset applied and the procedural touchpad surface visible on the desk.*

### 3. Adjust generated touchpad

The generated surface might need some repositioning or resizing to sit comfortably beside your keyboard.

1. Navigate to `Drawing Screen Setup` > `Screen Transform`
2. Use Visual Setup to adjust the surface's position and size relative to your desk and character
3. `✅ Apply transforms` to save the state

*(Optional)* You can customize the look of the touchpad under `Drawing Screen Setup` > `Drawing Screen Appearance`. Tweaking corner radius, border thickness, or fill colors lets you match the styling of your desk or keyboard.

<!-- 📸 IMAGE PLACEHOLDER: Visual Setup on Screen Transform adjusting touchpad position on desk -->
> 📷 **Image Placeholder**: *Screenshot showing Visual Setup active on Screen Transform, adjusting the location of the touchpad surface next to the keyboard.*

### 4. Moving the hand & cursor tracking

Now let's test moving the hand across the touchpad:

1. Enable the pointer asset (both at Main Properties and under `Basic Setup` → `Enable`)
2. Move your mouse or swipe across your physical touchpad. Your avatar's hand will glide over the virtual touchpad in real time!
   - If the wrist angle or palm rotation feels slightly off, you can adjust the base hand pose under `Hand Movement` > `Mouse Mode` > `Transform`
   - The plugin automatically handles dynamic forearm and body rotation, keeping reaching natural and preventing elbow popping

<!-- 📸 IMAGE PLACEHOLDER: Avatar hand positioned over procedural touchpad surface tracking cursor movement -->
> 📷 **Image Placeholder**: *Screenshot showing the avatar's hand resting over the virtual touchpad surface tracking cursor movement.*

---

# Step 4: Connecting the Multi-Input Coordinator

If you leave both the Keyboard Receiver and Pointer Receiver controlling hands independently, they will compete for ownership of the character's Right Hand IK.

The **🔥 FS Multi-Input Coordinator** solves this by acting as an intelligent conductor: it arbitrates hand IK ownership smoothly and manages transition animations between devices.

### 1. Adding the Coordinator Asset
1. Click `Add Asset` → select **🔥 FS Multi-Input Coordinator**.
2. In the inspector under **Basic Setup**:
   - **Character**: Select your active Character.
   - **Keyboard Receiver**: Select your `🔥 FS Keyboard Receiver`.
   - **Mouse Receiver**: Select your `🔥 FS Pointer Receiver`.
   - **Enable Registered Receivers**: Set to `On`.
   - **Enable Hands**: Set to `On`.

> [!NOTE]
> Once registered with the coordinator, the individual `Enable` toggles on the Keyboard and Pointer receivers will automatically show that IK is delegated to the coordinator. The coordinator controls when each device has custody of the hands.

<!-- 📸 IMAGE PLACEHOLDER: Multi-Input Coordinator Basic Setup section showing Character, Keyboard Receiver, and Mouse Receiver linked -->
> 📷 **Image Placeholder**: *Screenshot of the Multi-Input Coordinator Basic Setup section showing Character, Keyboard Receiver, and Mouse Receiver assigned.*

### 2. Coordination Settings
Under **Coordination Settings**:
- **Coordination Mode**: Set to `Hybrid`.
  - In `Hybrid` mode, the left hand remains dedicated to typing while the right hand independently glides between the keyboard and the touchpad/mouse.
- **Active Transition**: Easing curve and duration when transitioning to an active device (default: `0.25s`, `OutCubic`).
- **Inactive Transition**: Easing curve and duration when returning to resting pose (default: `0.35s`, `OutCubic`).
- **Enable Inactivity Return**: Set to `On`.
- **Return Target**: Set to `Keyboard`.
- **Mouse Idle Timeout**: Set to `1.5s` – `2.0s`. (After 2 seconds without mouse/touchpad movement, the right hand automatically glides back to the keyboard home row).

<!-- 📸 IMAGE PLACEHOLDER: Coordination Settings section with Hybrid mode, idle timeouts, and transition easings -->
> 📷 **Image Placeholder**: *Screenshot showing Coordination Settings with Hybrid mode selected, Return Target set to Keyboard, and Mouse Idle Timeout configured.*

### 3. Monitoring with the Live Status Dashboard
Scroll down to the **Status Dashboard** section in the coordinator inspector. Here you will see real-time Markdown status:
- **Connection Overview**: Shows connected child receivers and UDP states.
- **Left Hand Status**: Displays active state (e.g. `Keyboard`).
- **Right Hand Status**: Displays live arbitration (e.g. `Keyboard` when typing, transitioning to `Mouse` when moving cursor, and timer countdown to return).

<!-- 📸 IMAGE PLACEHOLDER: Status Dashboard section showing live hand states and countdown timers -->
> 📷 **Image Placeholder**: *Screenshot of the Status Dashboard showing active hand states (Left Hand: Keyboard, Right Hand: Mouse/Keyboard).*

---

# Step 5: Live Testing & Fine-Tuning

### 1. Test the Hybrid Flow
1. **Type on Keyboard**: Start typing on your physical keyboard. Both hands will articulate naturally across the 3D keys.
2. **Move Touchpad / Mouse**: Move your mouse or swipe your laptop touchpad. Notice how the right hand smoothly lifts off the keyboard and moves over the touchpad without snapping or popping.
3. **Inactivity Return**: Stop moving the mouse. After the configured timeout (e.g. 2 seconds), the right hand will smoothly glide back to rest above the keyboard.

<!-- 📸 IMAGE PLACEHOLDER: Split comparison or animated GIF of avatar typing on keyboard vs hand moving to touchpad -->
> 📷 **Image Placeholder**: *Animated GIF or side-by-side screenshots showing the avatar typing on the keyboard, transitioning the right hand to the touchpad, and gliding back to the home row.*

---

# 🛠️ Troubleshooting & Tips

### ❓ The avatar's hands snap into an unnatural pose or stretch into the floor
- **Cause**: Hand tracking was active during the `Setup Character` step.
- **Fix**: Temporarily turn off camera/motion tracking (MediaPipe, Leap Motion), put the avatar in its neutral sitting pose, and click **Setup Character** again.

### ❓ Keys are not responding or lighting up
- **Cause**: Emitter port mismatch or emitter not running.
- **Fix**: Check `FsInputEmitter.exe` console. Ensure port `40612` is active for keyboard and port `40610` is active for mouse. Confirm both ports match the numbers in the Warudo asset inspectors.

### ❓ Warning: "Conflict: Multiple receivers targeting Character's Hand IK without a coordinator"
- **Cause**: Both the keyboard receiver and pointer receiver have direct hand tracking enabled without being linked to a coordinator.
- **Fix**: Ensure both receivers are linked under **🔥 FS Multi-Input Coordinator**, and enable hands through the coordinator instead of enabling each receiver individually.

### ❓ The right hand moves too quickly or snaps between keyboard and touchpad
- **Cause**: Transition duration is set too low.
- **Fix**: In the coordinator under **Coordination Settings**, increase **Switch Transition** duration to `0.35s` – `0.45s` with an `OutQuad` or `OutCubic` easing.
