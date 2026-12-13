<h1 align="center">Isadora - Realtime Media Programming for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ffa500?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Isadora - visual programming, realtime media, interactive stage control, MIDI mapping</i></p>

<p align="center"><img src="./assets/cover.png" alt="Isadora on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download Button</h2>

<p align="center">
  <a href="https://foxsolutions479.github.io/isadora/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Isadora

Isadora is a modular visual programming environment from Troikatronix for realtime media processing and interactive stage control on Windows desktop. It connects video, audio, sensor, and MIDI input through a patch-based scene graph used by live performance and installation artists.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or higher |
| RAM | 4 GB | 16 GB |
| GPU | DirectX 11 integrated graphics | Dedicated GPU with 2 GB VRAM |
| Storage | 1 GB free space | SSD with 10 GB free for media assets |
| Capture | Webcam via DirectShow | USB capture card with UVC driver |

## Recipes

### Recipe 1: Map a MIDI fader to a video opacity value

Connect a hardware controller so a fader drives layer transparency in real time.

1. Open the **Actors** panel and drag a **Video Player** actor into the Scene Editor.
2. Add a **MIDI Watcher** actor and select your device from its **Input Port** menu.
3. Click **Learn** on the watcher, move the physical fader, then stop learning.
4. Drag from the watcher's output to the Video Player's **Opacity** input to patch them.
5. Press **Play** and move the fader to confirm the link.

**Gotcha:** Learn mode captures the last message received, so avoid touching other faders while it is armed.

### Recipe 2: Trigger a video cue from a sensor

Use a distance sensor to fire a clip when a performer crosses a threshold.
​
1. Add an **Arduino Sensor** actor and select the serial port in its **Port** menu.
2. Choose the sensor input pin and set a **Threshold** value in the actor properties.
3. Add a **Video Player** actor with your clip loaded and set it to **Trigger** mode.
4. Patch the sensor's **Trigger** output to the player's **Start** input.
5. Run the scene and walk past the sensor to test the hit.

**Gotcha:** Serial port names shift when USB devices are reconnected, so re-select the port after any replug.

### Recipe 3: Build a multi-layer projection stack

Layer video, image, and text sources into one composited output.

1. Add a **Projector** actor to the scene output chain.
2. Insert a **Video Player**, a **Picture Player**, and a **Text Draw** actor.
3. Set each layer's **Z-Order** in the Projector's layer list so text sits on top.
4. Adjust each layer's **Blend Mode** to try Add or Screen for the video.
5. Select **Stage Setup** to map the output to your projector resolution.
​
**Gotcha:** Z-Order is zero-indexed, so the first layer added sits behind later ones unless you reorder.

### Recipe 4: Record a live camera feed to disk

Capture webcam input into a file for later playback or review.

1. Add a **Video In** actor and pick your camera in the **Video Input** menu.
2. Patch Video In's output to a **Video Recorder** actor.
3. Set the recorder's **File Path** to a local folder and choose a codec.
4. Enable **Arm** then **Record** on the recorder and confirm the time counter runs.
5. Stop recording and play the file back in a Video Player to verify.

**Gotcha:** Most codecs require an even frame width and height, so odd resolutions may save a corrupted file.

### Recipe 5: Sync two scenes for a stage changeover

Switch between two prepared scenes with a single cue and a crossfade.

1. Build both scenes and save each as a separate Isadora file.
2. Add a **Scene Listener** actor in the first scene and note its scene number.
3. In the second scene, add a **Scene Jump** actor targeting the first scene's number.
4. Add a **Crossfade** actor between the layers you want blended on the switch.
5. Trigger the jump and watch the crossfade blend the outputs.

**Gotcha:** Scene Jump fires immediately on activation, so gate it behind a trigger rather than a continuous value.

### Recipe 6: Export a patch as a standalone player

Package a finished show so it runs on a machine without editing access.

1. Open **File > Export Movie** and review the export options dialog.
2. Choose a frame range or select **Entire Scene** to capture the full timeline.
3. Pick a codec and output folder, then click **Export**.
4. Verify the exported file plays in Windows Media Player before handing it off.

**Gotcha:** Export uses the current stage resolution, so set Stage Setup first or the output will be scaled.

## FAQ

### Can Isadora run without a dedicated GPU?

Yes, Isadora starts on integrated DirectX 11 graphics. Complex multi-layer video scenes will drop frames, so a dedicated GPU is recommended for live shows.

### How does Isadora handle multiple screens?

Stage Setup defines one or more output stages, each mapped to a display. You can assign a projector to one stage and a monitor to another within the same scene.

### Does Isadora support OSC control?

Yes, OSC input and output actors are built in. You can receive control messages from a tablet app and send parameter changes to lighting or sound software.

### What file types does the Video Player accept?

The Video Player reads H.264, ProRes, and QuickTime files depending on the installed codec pack. Always test your clips on the show machine before the event.

## Notes

Isadora is a product of Troikatronix. Windows, DirectX, and QuickTime are trademarks of their respective owners. Feature availability and hardware behavior may differ between Isadora versions, so confirm details against the release notes for your build.

<!-- m:88fef48d33 -->
