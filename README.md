# folding-umbrella-cad

## Project Overview
This project performs non-destructive reverse engineering on a commercial 6-rib folding umbrella. Key dimensions are measured with a digital vernier caliper, followed by CAD modeling and kinematic open/close simulation of the linkage mechanism.

## Reference Photos
![Umbrella Exterior](A%20Folding%20Umbrella.JPG)
![Bottom Frame Mechanism](Frame%20of%20the%20Umbrella.JPG)

## Key Measurements
| Component | Length (mm) | Width (mm) | Height (mm) | OD (mm) | ID (mm) | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Shaft | 150 | — | — | 10.5 | — | Multi-section telescopic tube |
| Top Notch | 7 | — | — | 15 | — | Holds 6 main ribs |
| Runner (Slider) | 25 | — | — | 16 | 11.5 | Slides along the shaft |
| Stretcher | 120 | 2.5 | 2.5 | — | — | Overall length; simplified bar |
| Upper Rib (Main Rib) | 65 | 4 | 5 | — | — | Top notch pin to folding joint |
| Outer Rib (Tip Rib) | 130 | 5 | 5 | — | — | Outer joint to canopy tip |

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
