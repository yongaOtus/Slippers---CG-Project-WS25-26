# Slippers

I built this scene in Blender and rendered it with Lightwave, a C++ renderer I extended during my Erasmus semester at Saarland University. The scene takes its inspiration from Henni Alftan’s *Samuel’s Slippers*. I wanted the light through the doorway to make the viewer feel invited into the room.

[Explore the interactive project report](https://yongaotus.github.io/Slippers---CG-Project-WS25-26/site/slippers.html) · [View the full-resolution render](output.jpg)

[![Slippers on a checkerboard floor in a sunlit interior](output.jpg)](output.jpg)

**Resolution** 1966 × 2925 pixels · **Render time** 6 min 26 s

## What I implemented

Starting from the course framework, I implemented cameras, lighting, materials, textures and Monte Carlo path tracing. For the final project, I added four features.

- **Alpha masking** lets a texture cut out parts of a surface.
- **Normal mapping** adds fine surface detail without extra geometry.
- **Rough dielectric materials** simulate the way frosted glass scatters light.
- **Denoising** uses Intel Open Image Denoise. I extended the renderer to output surface albedo for the denoising pass.

## Explore the project

In the report, hover over the alpha masking, normal mapping and denoising images to compare the results. The report also includes intermediate renders and asset credits. To view it offline, download the repository and open `site/slippers.html` in a browser.

The course framework is private, so this repository contains the render and project report only.
