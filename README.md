# folding-umbrella-cad

## Project Overview
This project performs non-destructive reverse engineering on a commercial 6-rib folding umbrella. Key dimensions are measured with a digital vernier caliper, followed by CAD modeling and kinematic open/close simulation of the linkage mechanism.

## Reference Photos
![Umbrella Exterior](A%20Folding%20Umbrella.JPG)
![Bottom Frame Mechanism](Frame%20of%20the%20Umbrella.JPG)

## Key Measurements
| Component | Length / Height (mm) | Width / OD (mm) | Thickness / ID (mm) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Shaft | TBD | OD: 10 | — | Multi-section telescopic tube |
| Top Notch | H: TBD | OD: 20 | ID: 10 | Holds 6 main ribs |
| Runner (Slider) | H: 20 | OD: TBD | ID: 10 | Slides along the shaft |
| Stretcher | L: 120 | W: TBD | H: TBD | Overall length; simplified bar |
| Upper Rib (Main Rib) | L: 65 | W: TBD | H: TBD | Top notch pin to folding joint |
| Outer Rib (Tip Rib) | L: 130 | W: TBD (or Ø) | H: TBD | Outer joint to canopy tip |

## CAD Modeling & Simulation
* **Software**: Fusion / SolidWorks / Onshape *(keep the one you use)*
* **Workflow**: Modeled one complete rib-and-linkage sub-assembly first, verified the sliding motion, then applied a 6-instance circular pattern around the central shaft.
* **Files**: Raw CAD files and universal `.step` exports *(to be uploaded)*.

## Challenges & Solutions
* **Challenge 1**: Linkage joints are riveted together and cannot be disassembled without damaging the umbrella.
  * **Solution**: Measured hole-to-hole distances directly between rivet centers and simplified rivets as cylindrical pins in CAD.
* **Challenge 2**: Minor measurement deviations (e.g., `19.96 mm`).
  * **Solution**: Treated as manufacturing tolerances and rounded to nominal design values (e.g., `20 mm`).

## Next Steps
- [ ] Complete caliper measurements for all critical dimensions
- [ ] Build 3D parts and assembly in CAD
- [ ] Verify open/close kinematics and run interference detection
- [ ] Add exploded view and motion GIF/video
