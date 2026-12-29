# Spatial Webcam

Lightweight webcam head tracking for Windows. Spatial Webcam estimates yaw, pitch and roll from a single camera and sends those angles to [Spatial Bridge](https://github.com/contraplays/Spatial-Bridge), [OpenTrack](https://github.com/opentrack/opentrack) and other applications that accept OpenTrack-compatible UDP packets.

Use it to keep virtual speakers anchored to your screen as you turn your head, look around a simulator, or do both at once. Each receiver gets the same centered angles. You can run Spatial Webcam independently of either application.

**Version 0.2.0 · Private Windows x64 test build**  
This repository contains setup instructions and protocol documentation. The executable and private source are distributed separately for testing.

## Get started

1. Extract the portable ZIP and open **SpatialWebcam.exe**. Use Windows 10 or 11 x64 with Media Foundation and a compatible camera. No Python installation, account or model download is required.
2. Select your camera and click **Start camera**. Sit facing the monitor in even light. Five points should follow your eyes, nose and mouth.
3. Look straight ahead and click **Set center**. Press **C** while Spatial Webcam has focus to recenter.
4. Turn right, look up and tilt toward your right shoulder. Yaw, pitch and roll should each increase in turn. Try **Light** smoothing first. **Steady** reduces jitter at the cost of some responsiveness.
5. Turn on the outputs you need. All three can run simultaneously. **Stop camera** releases the camera and switches off all outputs.

## Connect your software

| Output | Destination | Receiver setup |
|---|---|---|
| Spatial Bridge | `127.0.0.1:4243` | Choose **Overview → Tracking source → OpenTrack** in Spatial Bridge. OpenTrack itself can stay closed. |
| OpenTrack | `127.0.0.1:4242` | Select **UDP over network** as input, match port 4242 and start tracking. |
| Custom | Defaults to `127.0.0.1:4244` | Enter the receiver’s IPv4 address and UDP port. It must understand the packet below. |

To check Spatial Bridge, leave audio stopped and confirm the angles change on Overview. Center in Spatial Webcam first. For a direct comparison turn off Reverse yaw and Auto-center in Spatial Bridge and check OpenTrack's raw input before mapping. Avoid sending another stream back to the same listener.

### Set a custom destination

Under **UDP Outputs**, click **Custom…**. Enter a numeric IPv4 address and port from 1 to 65535, then click **Save**. Use **Tab** to move between fields, **Enter** to save or **Esc** to cancel. Saving leaves Custom off. Switch it on when ready.

For an app on this computer, keep `127.0.0.1` and match its listening port. For another PC on a trusted network, use that PC’s IPv4 address and listening port. For example, if the receiver listens at `192.168.1.25:5000`, enter `192.168.1.25` and `5000`. Confirm the address before sending. The two built-in destinations are reserved. Hostnames and IPv6 are unsupported.

## UDP packet format

Each datagram contains **48 bytes**, encoded as six little-endian 64-bit floating-point numbers, in order.

| Byte offset | Value |
|---|---|
| 0, 8, 16 | X, Y, Z always zero. Only rotation is tracked. |
| 24 | Yaw in degrees, positive right |
| 32 | Pitch in degrees, positive up |
| 40 | Roll in degrees, positive right tilt |

There is no header, timestamp or acknowledgement. Each enabled receiver gets one packet per valid centered frame. On tracking loss, sending pauses. A receiver may retain the last pose. Set center again after prolonged loss or multiple detected faces.

## Privacy and controls

Frames and landmarks are processed in memory on this PC. Spatial Webcam does not record video, use the microphone, identify people or upload images. Only the angles and three zero values are sent. UDP is unencrypted and unauthenticated. Send only to trusted destinations.

The custom IP and port are saved in `%LOCALAPPDATA%\Spatial Webcam\destination.txt`. If Windows prevents saving, the setting lasts for the current session. The camera and all outputs start off. Hiding the preview or minimizing the window leaves tracking active. Press **Esc** outside the address editor to stop capture, or close the app.

## Troubleshooting

- **No camera** — Close other camera apps, check Windows desktop camera permissions, then select **Rescan**. Windows N may need the Media Feature Pack.
- **Unsteady angles** — Improve lighting, keep your face centered and try Steady smoothing. Face score measures detection strength, not angle accuracy. Processing time excludes camera and receiver delays.
- **No movement in the receiver** — Check that the camera is centered, the correct output is on, the port matches, and the receiver supports this packet format. A successful UDP send does not confirm delivery.
- **Windows warning** — This private build is unsigned. If security software flags it, leave it quarantined.

See [third-party notices](NOTICES.txt) for the YuNet model and build credits.
