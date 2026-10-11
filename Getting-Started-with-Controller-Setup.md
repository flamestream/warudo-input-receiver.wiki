# Installing the Warudo Plug-in
Head to the [Steam Workshop Item ](https://steamcommunity.com/sharedfiles/filedetails/?id=3279857531) and subscribe to it.  
It will add to your Warudo app new Assets and Nodes.

<p align="center"><img src="https://github.com/user-attachments/assets/196abe24-276c-47b9-b757-cfd9a1d14d36" width="800" /></p>


# Installing and Using the Emitter
The plug-in does not work on its own. It needs an emitter that would send it device signals.  
The emitter can be downloaded from the [Project page](https://github.com/flamestream/input-device-emitter/releases/latest).  
Unzip the content of the file, then run `FsInputEmitter.exe` and choose which device(s) to track.

Here is a general table for which channels tracks which popular devices

| Compatible Devices | Channel | 
| ------------------ | ------- |
| Xbox Controllers (One, Series X/S, 360) | XInput |
| Xbox-compatible Controllers | XInput |
| PS4, PS5 Controllers | DirectInput |
| Nintendo Switch Pro Controller | DirectInput |
| Wheel, hand brakes, shifters, pedal | DirectInput |

> [!NOTE]
> For all modern and legacy Xbox controllers, **XInput** is recommended. The GameInput channel is experimental.

> [!TIP]
> You can divert input signal to other channels with some programs if your device is not detected.
> For example, reWASD can be used to make the Nintendo Switch controller behave like an Xbox controller and have it be listenable from the XInput channel.

<p align="center"><img src="https://github.com/user-attachments/assets/c482a6d1-9101-4896-8664-3f215e00a742" width="800" /></p>

> [!TIP]
> The emitter can only wait signals of a single device per channel.   
> To listen to more devices, you may run multiple instances of the program emitting at different ports, or combine them into a single virtual gamepad.

# Choosing a Compatible Receiver Asset
Each channel has its own corresponding Receiver Asset (e.g. `🔥FS XInput Receiver`, `🔥FS DirectInput Receiver`, or `🔥FS GameInput Receiver`). In this guide, we'll be using an `🔥FS GameInput Receiver` as an example (the configuration process is identical across all controller receivers).  
Ensure that the port is matching the one shown in the application.

<p align="center"><img src="https://github.com/user-attachments/assets/05ab5964-4f80-4e87-9738-d06080f64e7a" width="800" /></p>

# Configuring Device Signals

## Importing from Bound Prop
The prop that you are using may come with signal settings. In that scenario, using the import function will automatically read them and configure the signals and even possibly finger animations.

<p align="center"><img src="https://github.com/user-attachments/assets/23799678-3c4a-42e8-9c43-3d8324f92591" width="400" /></p>

## Generating from Template
If not available from the prop, popular templates are available to be generated. Even if your device is not exactly listed there, it is recommended to start with one that looks similar and edit from there.

<p align="center"><img src="https://github.com/user-attachments/assets/fe422719-6ccc-4955-8c2f-43d1e76efd10" width="400" /></p>

## Testing and Seeking Signals
Individual signals can be tested directly on the asset. For each signal, a 🌑 icon can be seen at the left. It will turn to a 🌕 icon when activity is detected.

Yet-to-be defined buttons can be detected by running the `🔍Identify Button` tool.  
After enabling it, press any button on your device and it will inform you about the corresponding button index.

<p align="center"><img src="https://github.com/user-attachments/assets/d9d8db4a-35d7-49fa-861e-1a564b03d602" width="800"></p>

Axis signals active state can be configured to handle cases where the starting point is not zero, but 0.5.

<p align="center"><img src="https://github.com/user-attachments/assets/9bf1fcac-26fd-4dda-b04f-c871f38e8905" width="600" /></p>

# Binding Signals to Character
The asset provides a few generated animations that can be set up without blueprints.  
Before that, the asset will need to record your character holding the prop.  
Select a suitable pose that holds the device and/or use IK to position hands around it.

When `💾 Save State` is clicked, the following will be recorded:
- Hand position for both hands
- Prop position relative to both hands and the character
- Finger rotations

After giving control to your character, you may choose a new idle pose.  
The recorded position vs. the new idle pose may have an unwanted offset. To fix this, you may move the `🔥🎮 Mover` asset to reposition it to a more suitable location.

https://github.com/user-attachments/assets/4a6bb94e-06fc-4687-9db7-652cc87088ba

> [!TIP]
> If you disable control and enable it back on, the mover will go back to the original recorded position.  
> To keep this from happening, the recorded mover's coordinates can be set under `Saved Bindings Data (For experts only)`.

<p align="center"><img src="https://github.com/user-attachments/assets/7fbcf836-cdcc-4ac7-b30b-c65e0fc64872" width="600" /></p>

# Prop Motion
Another type of generated animation is prop motion. A signal can be configured to move the prop a certain way, creating hand motion. They are defined under Signal Definitions section > Prop motion subsection of a particular signal. 

<p align="center"><img src="https://github.com/user-attachments/assets/402c2d73-13ae-4a19-bc19-5bace8315a49" width="800" /></p>

The motion can be adjusted at a macro level, enabling more visible and exaggerated movements.

https://github.com/user-attachments/assets/4835871a-43a2-4652-b49c-9b1004b6f218

# Hand tracking
When using a hand tracker, switching which hand is wanted to have the prop attached to is often a wanted behaviour.  
This is possible with a bit of setup.

<p align="center"><img src="https://github.com/user-attachments/assets/1b8f674c-32c7-4c89-adf2-a1e68b5d5bf0" width="900" /></p>

The non-tracked hand can also be configured to your liking.

https://github.com/user-attachments/assets/0654f9ed-1f81-4b64-a5ad-23a295d64a53


