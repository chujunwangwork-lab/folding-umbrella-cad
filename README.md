# folding-umbrella-cad

## Project Overview
This project performs non-destructive reverse engineering on a commercial 6-rib folding umbrella. Key dimensions are measured with a digital vernier caliper, followed by CAD modeling and kinematic open/close simulation of the linkage mechanism.

## Reference Photos
<p align="center">
  <img src="A%20Folding%20Umbrella.JPG" width="45%" alt="Umbrella Exterior" />
  <img src="IMG_6532.JPG" width="45%" alt="Bottom Frame Mechanism" />
</p>

## Key Measurements
| Component | Color | Length (mm) | Width (mm) | Height (mm) | OD (mm) | ID (mm) | Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Shaft | 🔵 Blue | 150 | - | - | 10.5 | - | Multi-section telescopic tube |
| Top Notch | 🟠 Orange | 7 | - | - | 15 | - | Holds 6 main ribs |
| Runner (Slider) | 🟢 Green | 25 | - | - | 16 | 11.5 | Slides along the shaft |
| Stretcher | 🔴 Red / 🟡 Yellow | 120 | 2.5 / 1.5 | 2.5 / 1 | - | - | Overall length; simplified bar |
| Upper Rib (Main Rib) | 🟣 Purple | 65 | 4 | 5 | - | - | Top notch pin to folding joint |
| Outer Rib (Tip Rib) | ⚪ Grey | 130 | 5 | 5 | - | - | Outer joint to canopy tip |

## CAD Modeling & Simulation
* **Software**: Autodesk Fusion 360
* **Workflow**: Modeled one complete rib-and-linkage sub-assembly first, verified the sliding motion with `Slider` and `Revolute` joints, then applied a 6-instance circular pattern around the central shaft.
* **Files**:
  * Universal 3D assembly export — [`folding umbrella frame.step`](./folding%20umbrella%20frame.step) *(click the download icon on the top-right to download)*
  * Interactive 3D web preview — [`folding umbrella-1.stl`](./folding%20umbrella-1.stl) *(rotate & zoom directly in GitHub)*

### Kinematic Motion Study
<p align="center">
  <img src="Screenshot%202026-12-22%20at%2000.12.40.png" width="48%" alt="Full-Open CAD Frame" />
  <img src="Frame%20Moving.gif" width="48%" alt="Folding Umbrella Motion" />
</p>
<p align="center">
  <em>Left: Full-open CAD frame (color-coded by component) &nbsp;|&nbsp; Right: Open/close linkage simulation</em>
</p>

## Challenges & Solutions
* **Challenge 1**: Linkage joints are riveted together and cannot be disassembled without damaging the umbrella.
  * **Solution**: Measured hole-to-hole distances directly between rivet centers and simplified rivets as cylindrical pins in CAD.
* **Challenge 2**: Minor measurement deviations (e.g., `19.96 mm`).
  * **Solution**: Treated as manufacturing tolerances and rounded to nominal design values (e.g., `20 mm`).

## Project Milestones
- [x] Complete caliper measurements for all critical dimensions
- [x] Build 3D parts and assembly in Fusion 360
- [x] Verify open/close kinematics and run interference detection
- [x] Add motion GIF and interactive `.stl` web preview
