# blood-webcam

[![BloodPkg](https://bloodpkg.org/badge/bchan930/blood-webcam.svg)](https://bloodpkg.org/pkg/bchan930/blood-webcam/)

Webcam frames for [Blood](https://github.com/anomalyco/blood) programs on Windows. Blood only: no C shim, no helper DLL.
It uses Video for Windows (`avicap32.dll`), an old plain C interface that Windows 11 still has. Early, and tried with one USB camera.

**Status: a probe.** Frames arrive and change from one to the next, but every frame captured so far was almost black (a covered lens or a dark room), so a recognisable picture has not been confirmed yet.

```blood
provide { webcam.Vfw } {
    for d in webcam.devices() { .. }            // d.index, d.name; the camera stays off
    let camera = webcam.open(0, 640, 480)?      // the camera goes on
    let frame = webcam.grab(mut camera)?        // frame.width, frame.height, frame.rgb (top row first, 3 bytes a dot)
    webcam.close(mut camera)                    // the camera goes off
}
```

Failures are `webcam.CameraError { why }`.

## Install

```sh
blood pkg add https://github.com/bchan930/blood-webcam --tag v0.1.0 --name webcam --path webcam --allow-ffi --allow-callback blood_webcam_frame
```

The package sits in the `webcam` folder of this repository, hence `--path webcam`. It calls Windows directly and receives frames through one callback, so both must be allowed.

## What works

- YUY2, RGB24 and RGB32 frames, turned into RGB. `open` asks for these even if the camera starts in MJPG.
- If the camera does not know the size you ask for, you get 640x480. Read `camera.format`.

## What does not

- MJPG frames: `grab` refuses them, `grab_raw` hands you the JPEG bytes. Large sizes are often MJPG only.
- Speed: about 8 frames a second with `grab` on the camera tried, in low light. Streaming (`WM_CAP_SEQUENCE_NOFILE`) gave about 15 with the
  same callback, but it blocks its thread, so it is not in the library yet.
- `open` takes 1.5 to 3.5 seconds.
- `devices` lists drivers, not cameras: Windows usually shows one, "Microsoft WDM Image Capture (Win32)". With several cameras Windows may
  open its own dialog to choose. That has not been tried.
- Use a camera from the thread that opened it.
- Windows only.

## Privacy

Frames stay in memory. The library writes no files, does not touch the clipboard and records no sound. Always `close`.
`probe` prints only sizes, times, mean brightness and the difference between frames.

## Try it

```sh
blood test
blood build probe.main -o out/probe.exe
out/probe.exe         # list drivers
out/probe.exe grab    # turn the camera on for 30 frames
```
