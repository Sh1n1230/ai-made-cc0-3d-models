# Stone Door

A heavy stone slab door in a stone frame, with scrape marks on the threshold.

![Stone Door](previews/overview.jpg)

<table><tr><td><img src="previews/half-open.jpg" width="280" alt="Stone Door: half-open"></td><td><img src="previews/open.jpg" width="280" alt="Stone Door: open"></td><td><img src="previews/back.jpg" width="280" alt="Stone Door: back"></td></tr></table>

| Model | Description | Triangles | Size (m) | Files |
| --- | --- | --- | --- | --- |
| `SM_StoneDoor` | The frame and slab are separate objects. The slab pivots at its hinge edge | 11,032 | 1.73 × 0.39 × 2.5 | [FBX](models/SM_StoneDoor.fbx) · [GLB](models/SM_StoneDoor.glb) |

Sizes are width × depth × height.

To open the door, rotate `SM_StoneDoor_Slab` around the vertical axis.

## Textures

Two 2048 px texture sets: frame and slab.

Texture channels:

| File | Contents |
| --- | --- |
| `*_BaseColor.png` | Color (sRGB) |
| `*_Normal.png` | Normal map (OpenGL, +Y) |
| `*_MetallicSmoothness.png` | Red: metallic, alpha: smoothness (Unity layout) |
| `*_AO.png` | Ambient occlusion |

The FBX files use the PNG textures in the same folder. In your engine, assign the metallic/smoothness and AO maps by hand. The GLB files have all maps built in as 2048 px JPEG.
