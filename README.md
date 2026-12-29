# Spatial Webcam

*Real-time, webcam-based head tracking for Windows.*

Spatial Webcam turns a standard webcam into a head tracker, capturing your head movements and transmitting them to compatible applications through UDP.

Using facial landmarks, Spatial Webcam estimates your head orientation in real time, allowing you to experience head-tracked spatial audio, control simulator cameras and interact with compatible software without specialized tracking hardware.

Lightweight, portable and processed entirely on your computer.

**[Download Spatial Webcam v0.3.2 (Windows x64 ZIP)](https://github.com/contraplays/Spatial-Webcam/releases/download/v0.3.2/Spatial-Webcam-v0.3.2-Portable.zip)** · [All Releases](https://github.com/contraplays/Spatial-Webcam/releases) · [Support on Patreon](https://www.patreon.com/cw/u4449480/shop)

---

## How It Works

Spatial Webcam identifies facial landmarks and uses their relative positions to estimate three degrees of freedom (3DoF).

| Axis | Movement |
|---|---|
| **Yaw** | Turning your head left or right |
| **Pitch** | Looking up or down |
| **Roll** | Tilting your head toward either shoulder |

Each axis can be enabled or disabled independently, giving you control over which movements are transmitted. All three start enabled. Unchecked axes send zero.

## What Can I Use It For?

### Head-Tracked Spatial Audio

Pair Spatial Webcam with [Spatial Bridge](https://github.com/contraplays/Spatial-Bridge) to experience immersive, head-tracked 3D audio through standard stereo headphones or a physical surround sound system.

As you turn your head, the virtual soundstage remains anchored to your listening environment.

### Gaming and Simulation

Send head movements to [OpenTrack](https://github.com/opentrack/opentrack) or other compatible applications to control in-game cameras in supported flight simulators, racing simulators and games.

### Simultaneous Audio and Camera Tracking

Spatial Webcam can provide tracking data to Spatial Bridge, which can then forward the same movements to OpenTrack.

```mermaid
flowchart TD
    A[Webcam] --> B[Spatial Webcam]
    B --> C[Spatial Bridge]
    C --> D[Head-Tracked Spatial Audio]
    C --> E[OpenTrack]
    E --> F[Game or Simulator]
```

One webcam provides motion tracking for both experiences. For this setup, enable **Spatial Bridge** in Spatial Webcam and **Forward to OpenTrack** in Spatial Bridge. Leave **Custom** off to avoid sending duplicate data to OpenTrack.

---

## Getting Started

1. Download and extract Spatial Webcam.
2. Launch `SpatialWebcam.exe`.
3. Select your webcam and click **Start camera**.
4. When the banner appears in the camera preview, face your screen and press **C** or select **Set center**. Do this once per camera session to start sending tracking data.
5. Choose which tracking axes to transmit.
6. Enable your preferred UDP output.

Press **C** while Spatial Webcam is focused to recenter your head position.

If the camera loses sight of you, UDP output pauses. Tracking and transmission resume automatically after three consecutive valid frames with one face in view. Your center and selected outputs stay in place.

## Tracking Options

### Motion Smoothing

| Option | Description |
|---|---|
| **Off** | Immediate response without additional smoothing. |
| **Light** | Balanced responsiveness and stability. |
| **Steady** | Increased smoothing to reduce unwanted movement and jitter. |

### UDP Outputs

#### Spatial Bridge

Transmits head orientation directly to Spatial Bridge.

In Spatial Bridge, select **Overview → Tracking source → OpenTrack**.

OpenTrack itself does not need to be running.

#### Custom

Specify a destination IPv4 address and UDP port to transmit tracking data to compatible applications. Select **Custom…**, enter the address and port, then save and enable the output.

| Application | IP address | Port |
|---|---|---|
| Spatial Bridge | 127.0.0.1 | 4243 |
| OpenTrack via Custom | 127.0.0.1 | 4242 |
| Custom | User-defined | User-defined |

Both outputs can operate simultaneously. Receivers must accept OpenTrack-compatible UDP packets containing six little-endian doubles in the order X, Y, Z, yaw, pitch and roll. Position values are zero and angles are in degrees.

---

## Requirements

- Windows 10 or 11 (64-bit)
- Windows-compatible webcam
- Windows Media Foundation
- Adequate facial lighting

No specialized tracking hardware, separate AI runtime, Python installation or internet connection is required.

## Privacy

**Your camera footage stays on your computer.**

Spatial Webcam processes camera frames locally. It does not record footage, identify individuals, create biometric profiles or transmit facial images or landmarks.

Only head orientation data is transmitted to enabled UDP destinations.

UDP transmission is unencrypted. Use trusted destinations.

## Known Limitations

- Tracking accuracy depends on lighting, camera placement and facial visibility.
- Excessive head rotation or facial obstruction may interrupt tracking.
- Multiple detected faces pause tracking.
- Positional tracking (X, Y and Z) is currently unsupported.

## Why Did I Make This?

While developing Spatial Bridge, I realized that making spatial audio hardware-independent was only half the equation. You still needed something capable of tracking your head.

Then I looked at the webcam sitting on top of my monitor.

Spatial Webcam began as a standalone experiment to determine whether an ordinary webcam could provide the tracking data needed for immersive spatial audio. It worked well enough that keeping it independent made more sense.

**The goal is simple — make head tracking accessible using hardware you may already own.**

---

## License and Support

Spatial Webcam is provided free of charge for personal, noncommercial use. Third-party components remain subject to their [respective licenses](NOTICES.txt).

The software is provided **"as is"**, without guarantees of performance, accuracy or compatibility.

[Report an Issue](https://github.com/contraplays/Spatial-Webcam/issues) · [Support on Patreon](https://www.patreon.com/cw/u4449480/shop)
