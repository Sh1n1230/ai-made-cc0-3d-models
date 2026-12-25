# Campfire

An unlit campfire: a ring of stones, stacked logs, and ash.

![Campfire](previews/overview.jpg)

<table><tr><td><img src="previews/close.jpg" width="280" alt="Campfire: close"></td><td><img src="previews/top.jpg" width="280" alt="Campfire: top"></td><td><img src="previews/firelight.jpg" width="280" alt="Campfire: firelight"></td></tr></table>

| Model | Description | Triangles | Size (m) | Files |
| --- | --- | --- | --- | --- |
| `SM_Campfire` | The three parts are separate objects: stones, logs, and ash | 14,240 | 1 × 0.99 × 0.45 | [FBX](models/SM_Campfire.fbx) · [GLB](models/SM_Campfire.glb) |

Sizes are width × depth × height.

The flames and light in the firelight preview are not included.

## Textures

Three 2048 px texture sets: stone, log, and ash.

Texture channels:

| File | Contents |
| --- | --- |
| `*_BaseColor.png` | Color (sRGB) |
| `*_Normal.png` | Normal map (OpenGL, +Y) |
| `*_MetallicSmoothness.png` | Red: metallic, alpha: smoothness (Unity layout) |
| `*_AO.png` | Ambient occlusion |

The FBX files use the PNG textures in the same folder. In your engine, assign the metallic/smoothness and AO maps by hand. The GLB files have all maps built in as 2048 px JPEG.
