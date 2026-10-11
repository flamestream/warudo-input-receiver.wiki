# Getting Started with Keyboard and Touchpad / Mouse Setup

This guide walks you through setting up real-time physical keyboard typing and mouse/touchpad tracking in Warudo using **FS Input Receiver v6.0+** and **FS Input Device Emitter v6.0+**.

With this setup, your avatar will type on a 3D keyboard in real time, seamlessly glide their hand over to the touchpad or mouse when you move your cursor, and naturally return to typing rest when you stop moving your mouse.

<a href="https://youtu.be/eeC-XO7POlk" target="_blank">
  <img src="https://youtube.com" alt="Watch Video" style="width:100%; max-width:600px;" />
</a>


---

# Prerequisites & Installation

Before starting, ensure you have the following installed:

1. **Warudo 0.15.1+**: Update Warudo to the latest version.
2. **FS Input Receiver Plugin**: Subscribe to the plugin on the [Steam Workshop Item](https://steamcommunity.com/sharedfiles/filedetails/?id=3279857531).
3. **FS Input Device Emitter**: Download the latest release (`v6.0+`) from the [Emitter Project Page](https://github.com/flamestream/input-device-emitter/releases/latest).
4. **Demo Finger Animations (Recommended)**: Subscribe to the [Demo Animations on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3817573521).
5. **Desk & Props**: A virtual desk prop, keyboard prop, and laptop/touchpad prop in your Warudo scene.

<!-- 📸 IMAGE PLACEHOLDER: Steam Workshop item for FS Input Receiver and Demo Animations subscription page -->
> 📷 **Image Placeholder**: *Screenshot of the Steam Workshop page showing FS Input Receiver and the Demo Animations pack subscribed in Warudo.*

---

# Step 1: Running the Input Emitter

The plugin does not capture physical Windows inputs directly; it listens to UDP packets broadcasted by **FS Input Device Emitter**.

1. Extract the downloaded `FsInputEmitter-6.0.0.zip` to a folder.
2. Run `FsInputEmitter.exe`.
3. Select both **Pointer (Mouse/Touchpad/Pen)** and **Keyboard**:
   - **Pointer Channel**: Default port `40610` (`1P` stream)
   - **Keyboard Channel**: Default port `40612` (`1K` stream)

| Input Type | Default Port | Packet Tag |
| :--- | :---: | :---: |
| **Pointer (Touchpad / Mouse)** | `40610` | `1P` |
| **Keyboard** | `40612` | `1K` |

> [!NOTE]
> **Antivirus Notice**: Windows Defender or your AV may flag the emitter because it uses low-level Win32 hooks (`WH_KEYBOARD_LL` and `WH_MOUSE_LL`) to detect global key and mouse events. You may need to click "More Info" -> "Run Anyway" or add an exclusion.

<!-- 📸 IMAGE PLACEHOLDER: FsInputEmitter console running with Pointer (40610) and Keyboard (40612) active -->
> 📷 **Image Placeholder**: *Screenshot of FsInputEmitter console window showing Pointer (port 40610) and Keyboard (port 40612) broadcasting.*

---

# Step 2: Setting up the Keyboard Receiver

Add a new **🔥 FS Keyboard Receiver** asset to your scene (`Add Asset` → `🔥 FS Keyboard Receiver`).

<!-- 📸 IMAGE PLACEHOLDER: Adding 🔥 FS Keyboard Receiver asset in Warudo asset menu -->
> 📷 **Image Placeholder**: *Screenshot showing "🔥 FS Keyboard Receiver" being selected and added in the Warudo Asset creation menu.*

### 1. Basic Setup & Character Assignment
1. In the asset inspector under **Basic Setup**, select your active **Character**.
2. Verify the UDP **Port** is set to `40612`.

### 2. Choosing a Keyboard Layout Preset
Under **Virtual Keys**:
1. Choose a **Layout Preset** matching your physical keyboard:
   - `Standard Full (104-key)`
   - `Compact Full (96%)`
   - `Tenkeyless (80%)`
   - `Compact (75%)`
   - `Keychron Q11 Split (75%)`
   - `Compact (65%)`
   - `Compact (60%)`
   - `Ergonomic Fanned Southpaw (96%)`
2. Position the virtual keyboard root transform so the 3D keycaps align neatly with your desk or keyboard prop.
3. You can customize the keycap appearance (border thickness, corner rounding, and active emissive glow color when pressed).

<!-- 📸 IMAGE PLACEHOLDER: Keyboard Receiver Virtual Keys inspector with Layout Preset dropdown and 3D floating keys on desk -->
> 📷 **Image Placeholder**: *Screenshot showing the Virtual Keys section with Layout Preset selection and 3D floating keys aligned over a keyboard prop on the desk.*

### 3. Automatic Character Calibration (`Setup Character`)
To make the avatar's hands reach the keys accurately without distorting arm posture:

1. **Preconditions Checklist**:
   - Turn **OFF** any motion or hand tracking temporarily (MediaPipe, Leap Motion, VR tracking). The avatar must remain still.
   - Pose your avatar in a natural resting pose (hands hovering naturally over the keyboard home row).
2. Expand **Setup Character** (`AutoSetup`).
3. Click **Setup Character** (`AutoSetupFromCharacterPose`).
4. Warudo will automatically compute the key reach origin, record the base hand posture, and set up the scale-invariant wrist reaching target.

<!-- 📸 IMAGE PLACEHOLDER: Setup Character section with the "Setup Character" button highlighted and avatar hands resting over keys -->
> 📷 **Image Placeholder**: *Screenshot of the "Setup Character" inspector section with the Auto Setup button and visual guide gizmos around the hands.*

### 4. Binding Finger Animations
Under **Finger Movement**:
1. Click **Generate Bindings** to automatically assign each key on the layout to its natural typing finger (Thumb, Index, Middle, Ring, Pinky for both hands).
2. Assign the typing animation clips (from the subscribed Demo Animations pack).
3. Test by pressing keys on your physical keyboard: the virtual keys will light up and depress, and the avatar will strike the corresponding keys.

<!-- 📸 IMAGE PLACEHOLDER: Finger Movement section showing key bindings and finger animation clips -->
> 📷 **Image Placeholder**: *Screenshot of the Finger Movement section showing finger animation slots and active key indicators.*

---

# Step 3: Setting up the Pointer / Touchpad Receiver

Add a new **🔥 FS Pointer Receiver** asset to your scene (`Add Asset` → `🔥 FS Pointer Receiver`).

<!-- 📸 IMAGE PLACEHOLDER: Adding 🔥 FS Pointer Receiver in Warudo asset menu -->
> 📷 **Image Placeholder**: *Screenshot showing "🔥 FS Pointer Receiver" being selected in the Warudo Asset creation menu.*

### 1. Basic Setup
1. Select your active **Character**.
2. Set the UDP **Port** to `40610`.
3. Set **Tracked Hand** to `Right Hand` (or `Left Hand` if you use your left hand for touchpad/mouse navigation).

### 2. Touchpad Surface Calibration
1. In the **Screen / Surface** section, adjust the surface bounds gizmos:
   - **Origin Point**: Top-left corner of your virtual laptop touchpad or mousepad.
   - **Opposite Diagonal Point**: Bottom-right corner.
   - **Normal Point**: Orientation facing upward along the desk plane.
2. The avatar's hand will now correspond 1:1 with cursor movement over that desk area.

<!-- 📸 IMAGE PLACEHOLDER: Pointer Receiver surface calibration gizmo aligned to a touchpad prop on the desk -->
> 📷 **Image Placeholder**: *Screenshot of the visual surface calibration gizmo (Origin, Diagonal, Normal) aligned over the virtual touchpad prop on the desk.*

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
