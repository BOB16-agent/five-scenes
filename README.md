# Five Scenes

Five procedural scenes rendered in real time by fragment shaders. No models, no textures, no engine, no dependencies. One HTML file.

| | Scene | Technique |
|---|---|---|
| 01 | Mandelbulb | Sphere-traced distance estimator, orbit-trap colouring |
| 02 | The Caldera | Heightfield march from layered value noise, lava lake, atmospheric fog |
| 03 | The Corridor | Domain repetition inside a tube, emissive rings |
| 04 | Liquid Metal | Smooth-minimum sphere fusion, soft shadows, iridescent fresnel |
| 05 | Nebula | Volumetric density integration, procedural starfield |

## Controls

- `1`–`5` switch scenes, arrow keys cycle
- `space` pause, `a` toggle auto-advance, `h` hide UI, `s` save a PNG
- drag to orbit or look
- `copy this shader` puts the current fragment shader on the clipboard

URL parameters: `?scene=0-4`, `?still=1` (freeze time), `?t=5.5` (time value), `?res=1` (fixed render scale), `?ui=0` (no overlay).

Resolution scales itself to hold frame rate.
