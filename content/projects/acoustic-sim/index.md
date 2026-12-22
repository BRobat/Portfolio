---
# Draft until cover.png is added. Then add the image below and remove this line.
draft: true
pinned: true
order: 4
---

# Acoustic sim

A room acoustics simulator. Draw a room in 3D, pick the materials, place sound sources and listeners, and see how it will sound.

It simulates sound in two ways, and the results can be compared:

- **Rays**: image sources for the early reflections and ray tracing for the rest
- **Waves**: a wave simulation (FDTD) on a 3D grid, for the lower frequencies

The results are shown in the room as heatmaps, including loudness and speech intelligibility (STI), and as animations of the sound spreading. Each listener also gets its own plots.

The frontend is Angular and three.js, the backend is .NET with PostgreSQL.

[Source code on GitHub](https://github.com/BRobat/acoustic-sim)
