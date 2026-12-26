# Webcam Motion Capture (Unreal Engine)

> Animates an Unreal Engine character from a webcam, with no motion-capture suit.

Video from a webcam is analysed by MediaPipe, and the detected face and body motion drives a character in real time. This is the lightweight version of the project: **the plugins are not included.**

## How it works

Webcam or video → GStreamer → MediaPipe4U pose and face tracking → Live Link / Control Rig → character

## Files

- `mediapipeline4u.uproject` - Unreal project
- `Content/level/` - project levels, including `openworld` and `csv_animation`
- `Source/mediapipeline4u/` - C++ module
- `Config/` - project settings
- `clean_project.bat` - removes generated project files

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/Motion-Capture-System-Unreal-Engine.git
cd Motion-Capture-System-Unreal-Engine
```

The repository is large (about 1.8 GB), so `--depth 1` skips the older history.

1. Install Unreal Engine **5.5** and Visual Studio 2022 with the **Game development with C++** workload.
2. Right-click `mediapipeline4u.uproject` and choose **Generate Visual Studio project files**.
3. Open `mediapipeline4u.uproject`, let Unreal build the `mediapipeline4u` module when asked, then press **Play**.

Before opening the project, add the **MediaPipe4U** plugin set and the **GStreamer** plugin to a `Plugins` folder, and install the GStreamer runtime. The full version below includes the plugin source.

## Related project

[Motion-Capture-System-using-Unreal-Engine](https://github.com/DURKESH-KUMAR/Motion-Capture-System-using-Unreal-Engine) - the same project with plugins

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
