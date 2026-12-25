# Psychedelic Club

An animated low-poly club room with a dance floor, DJ booth, bar, mirror ball, moving lights, and glowing mushrooms.

![Psychedelic club](previews/overview.jpg)

- [`models/psychedelic-club.fbx`](models/psychedelic-club.fbx): 40 objects, 11,748 triangles, 12.83 × 10.4 × 5.58 m, with a 12-second animation at 30 fps
- [`models/psychedelic-club.glb`](models/psychedelic-club.glb): the same scene and animation, with glowing materials and transparent light beams already set up
- [`models/psychedelic-club.json`](models/psychedelic-club.json): material colors (linear RGB) and emission strengths

The materials are flat colors, with no textures. The files do not include the color cycling: to recreate it, shift the colors of the six `club_cycle_*` materials by one step per second. The `club_beam_*` materials are the light beams and should be transparent; the FBX imports them as opaque. To see inside the room from outside, hide the `Enclosure` object. The scene's lights are not included.
