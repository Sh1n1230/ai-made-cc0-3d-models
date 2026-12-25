# Stone Room

Modular pieces for building underground stone rooms on a 2 m grid.

![Stone Room](previews/overview.jpg)

<table><tr><td><img src="previews/wall.jpg" width="280" alt="Stone Room: wall"></td><td><img src="previews/floor.jpg" width="280" alt="Stone Room: floor"></td><td><img src="previews/ceiling.jpg" width="280" alt="Stone Room: ceiling"></td><td><img src="previews/firelight.jpg" width="280" alt="Stone Room: firelight"></td></tr></table>

| Model | Description | Triangles | Size (m) | Files |
| --- | --- | --- | --- | --- |
| `SM_StoneWall_A` | Wall | 1,532 | 2 × 0.31 × 3.1 | [FBX](models/SM_StoneWall_A.fbx) · [GLB](models/SM_StoneWall_A.glb) |
| `SM_StoneWall_B` | Wall with a different stone layout | 1,522 | 2 × 0.31 × 3.1 | [FBX](models/SM_StoneWall_B.fbx) · [GLB](models/SM_StoneWall_B.glb) |
| `SM_StoneWall_Door` | Wall with a doorway, visible from both sides | 1,186 | 2 × 0.35 × 3.1 | [FBX](models/SM_StoneWall_Door.fbx) · [GLB](models/SM_StoneWall_Door.glb) |
| `SM_StoneFloor_A` | Floor | 516 | 2 × 2 × 0.2 | [FBX](models/SM_StoneFloor_A.fbx) · [GLB](models/SM_StoneFloor_A.glb) |
| `SM_StoneFloor_B` | Floor with a different stone layout | 516 | 2 × 2 × 0.2 | [FBX](models/SM_StoneFloor_B.fbx) · [GLB](models/SM_StoneFloor_B.glb) |
| `SM_StoneCeiling` | Ceiling, visible from below | 472 | 2 × 2 × 0.2 | [FBX](models/SM_StoneCeiling.fbx) · [GLB](models/SM_StoneCeiling.glb) |

Sizes are width × depth × height.

Building a room:

- Place the pieces every 2 m. Rooms are 3 m high; walls extend 5 cm past the floor and ceiling to hide the joints.
- Walls connect in any order. Keep all floor and ceiling pieces facing the same way, or the stones at the edges will not line up.
- At corners, line up the end of one wall with the front face of the other.
- Import the normals from the file. Recalculating them makes the seams visible.
- The doorway fits the [wooden door](../wood-door/). It is also sized for the [stone door](../stone-door/), but that combination has not been test-assembled.

The previews also show the wooden door and the [campfire](../campfire/), which are separate sets.

## Textures

Two 4096 px texture sets: wall, and floor (shared with the ceiling).

Texture channels:

| File | Contents |
| --- | --- |
| `*_BaseColor.png` | Color (sRGB) |
| `*_Normal.png` | Normal map (OpenGL, +Y) |
| `*_MetallicSmoothness.png` | Red: metallic, alpha: smoothness (Unity layout) |
| `*_AO.png` | Ambient occlusion |

The FBX files use the PNG textures in the same folder. In your engine, assign the metallic/smoothness and AO maps by hand. The GLB files have all maps built in as 2048 px JPEG.
