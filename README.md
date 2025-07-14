# 🎥 MetaHuman Live Animation via Webcam (No Mocap Suit)

This Unreal Engine project demonstrates a **real-time facial and motion animation system** that uses **webcam input** captured through the **GStreamer pipeline**. Instead of relying on expensive motion capture suits, this system processes live video to drive the animation of a **MetaHuman** character directly inside Unreal Engine.

> 🔗 GitHub Repository: [Smartan-Unreal-Project](https://github.com/DURKESH-KUMAR/Smartan-Unreal-Project.git)

---

## 🎯 Project Goal

To develop a lightweight, cost-effective **motion capture alternative** by leveraging:
- A standard **webcam** for input
- **GStreamer** to capture and stream real-time video
- Data parsing to extract motion or facial cues
- **MetaHuman** character rigging in Unreal Engine for realistic animation

---

## 📽️ How It Works

1. The system captures **live webcam feed** using a GStreamer pipeline.
2. The video input is processed either inside or outside Unreal (depending on design) to extract facial and motion data.
3. The processed data is **mapped to the MetaHuman skeleton** via an animation blueprint.
4. The MetaHuman performs **real-time animation** without requiring a mocap suit.

---

## 🔧 Tech Stack

- 🎮 **Unreal Engine 5** – Real-time rendering and MetaHuman framework
- 📹 **GStreamer** – For capturing live webcam input via pipeline
- 🧍 **MetaHuman** – High-fidelity character from Epic Games
- ⚙️ **Live Link** (optional) – For streaming animation data
- 🧠 **Animation Blueprints** – To apply motion data to character rig
- 🛠️ **C++ / Blueprint Scripting** – For logic and integration

---

## 🧪 System Requirements

- ✅ **Windows 10/11** (64-bit)
- ✅ **Unreal Engine 5.0+**
- ✅ **GStreamer** (installed and in system PATH)
- ✅ **Webcam** (internal or external)
- ✅ **GPU** capable of real-time rendering

---

## 📁 Repository Structure

```bash
Smartan-Unreal-Project/
├── Config/
├── Content/
│   ├── MetaHuman/
│   ├── Blueprints/
│   └── GStreamer/
├── Source/
├── Smartan-Unreal-Project.uproject
└── README.md
