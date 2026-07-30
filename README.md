# VR & EEG Spatial Wayfinding Framework
> **Meta Quest 3 + g.tec Unicorn Hybrid Black + Unity LSL Integration**

This open-source framework provides a real-time, synchronized pipeline connecting a Meta Quest 3 VR headset with an 8-channel g.tec Unicorn Hybrid Black EEG system. Designed for cognitive spatial navigation experiments, it streams real-time event markers and raw EEG into LabRecorder (`.xdf` format).

---

## 1. System Requirements

### Hardware
* **VR Headset:** Meta Quest 3 (connected via Quest Link or Air Link)
* **EEG System:** g.tec Unicorn Hybrid Black (8-channel, 250 Hz sampling rate)
* **PC Specs:** Windows 10/11, dedicated GPU (NVIDIA RTX 2060+ recommended)

### Software & SDKs
* **Unity:** `2022.2.21f1` (Universal Render Pipeline - URP)
* **LSL Plugin:** `LSL4Unity` / `liblsl`
* **Recording Suite:** [LabRecorder (v1.16+)](https://github.com/labstreaminglayer/App-LabRecorder/releases)
* **EEG Driver:** Unicorn Suite / g.tec LSL Interface

---

## 2. Step-by-Step Setup Pipeline

Follow this exact sequence to start an experimental session:
[1. Unicorn Bluetooth] ──► [2. Open Unity VR Scene] ──► [3. Launch LabRecorder] ──► [4. Start Recording]
### Step A: Connect the EEG Headset
1. Turn on the **g.tec Unicorn Hybrid Black**.
2. Connect to the PC via Bluetooth using the Unicorn Suite.
3. Open the **Unicorn LSL Interface** application and start streaming the 8 raw EEG channels. Verify signal quality/impedance.

### Step B: Prepare the Unity VR Scene
1. Open Unity and launch `Assets/Scenes/Demo Scene.unity`.
2. Connect your **Meta Quest 3** via Link/Air Link.
3. Ensure the `LSL4Unity` Manager script is present in the scene to output experiment event markers.

### Step C: Configure LabRecorder
1. Launch `LabRecorder.exe`.
2. Click **Update Streams**.
3. Select both active streams:
   * `Unicorn` *(Continuous 8-channel EEG data)*
   * `UnityLSL_Markers` *(Discrete experiment markers: trial start, conditions, targets)*
4. Set the destination folder and filename format (e.g., `P01_Session1.xdf`).
5. Click **Start** in LabRecorder *before* entering Play mode in Unity.

---

## 3. Experimental Architecture & C# Scripts

This project includes a **4-Condition Spatial Wayfinding Task** designed to study visual cueing during spatial decision-making:

| Condition # | Name | Visual Cue Mechanics | C# Script |
| :---: | :--- | :--- | :--- |
| **1** | **HUD Center Arrow** | 3D relative pointer hovering in lower FOV pointing toward destination. | `HUDArrowPointer.cs` |
| **2** | **Ground Path** | Dynamic `LineRenderer` elevated slightly above street asphalt guiding to target. | `GroundPathDrawer.cs` |
| **3** | **Building Outline** | Target building mesh materials dynamically swap to high-visibility highlight. | `BuildingHighlighter.cs` |
| **4** | **Floating Beacon** | Volumetric light beam hovering above the target building roof. | Preset Transform |

### Core Controller Scripts
* **`WayfindingConditionManager.cs`:** Manages live switching between the 4 cue types and target designations during trials.
* **`ExprimentDataLogger.cs`:** Transmits synchronized LSL timestamps for trial starts, condition shifts, decision points, and completion events.

---

## 4. Troubleshooting & FAQ

#### Q: The Building Outline (Condition 3) isn't turning back to normal.
* **Cause:** `BuildingHighlighter.cs` didn't capture original `sharedMaterials` before swapping.
* **Fix:** Ensure `SaveOriginalMaterials()` runs in `Awake()` before setting `highlightMaterial`. Do not drag materials directly onto building meshes in the Scene view.

#### Q: The Ground Path (Condition 2) is missing or clipping through roads.
* **Cause:** Z-fighting with city asphalt geometry.
* **Fix:** Increase `heightAboveRoad` in `GroundPathDrawer.cs` (default `0.35f`) and ensure the material shader is set to `Universal Render Pipeline/Unlit` or `Transparent`.

#### Q: LabRecorder shows missing Unity markers.
* **Cause:** Unity LSL stream initialized after LabRecorder started searching.
* **Fix:** Hit **Update Streams** in LabRecorder *after* Unity Play mode has started, or start LabRecorder before entering Play mode.

---

## 5. Repository Structure
├── Assets/
│   ├── Scripts/               # C# logic (Wayfinding, LSL, Highlighting)
│   ├── Materials/             # Shaders & glowing materials (M_BeaconGlow)
│   └── Scenes/                # VR City Environment & Setup
├── Protocol/                  # Participant testing documentation
│   └── Quick_Start_Guide.pdf  # 1-Page lab bench reference sheet
└── SampleData/
└── sample_experiment.xdf  # Pre-recorded test file for EEG/LSL pipeline verification
