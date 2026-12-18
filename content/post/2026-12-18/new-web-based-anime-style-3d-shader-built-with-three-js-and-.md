---
title: "New Web-Based Anime-Style 3D Shader Built with Three.js and GLSL"
slug: "new-web-based-anime-style-3d-shader-built-with-three-js-and-glsl"
description: "A developer created a custom anime-style shader for 3D models that runs directly in web browsers using Three.js and GLSL, addressing a gap in available implementations."
date: 2026-12-18T22:09:11+05:30
tags: [Threejs, GLSL, Shader, Anime, WebGL]
categories: ["AI", "Computer Graphics", "Web Development", "Shaders", "3D Rendering"]
image: "https://avatars.githubusercontent.com/u/108447397?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New Web-Based Anime-Style 3D Shader Built with Three.js and GLSL

## 🎨 Overview
A developer created a custom anime-style shader for 3D models that runs directly in web browsers using Three.js and GLSL, addressing a gap in available implementations.

## ⚙️ Key Details

### Rendering Features
- Anime-style shading of 3D models using Three.js / GLSL
- Multiple characters with voiced interactions
- Live camera input integration
- Inverted hull outlines
- Anime face shadows using an SDF texture, switching between normal and mirrored UVs based on light direction
- Blinn-Phong Specular lighting
- Fresnel effect
- Rim lighting
- Time-of-day palettes with separate tints for light, rim, ambient, and shadow, all with adjustable strength
- GT tonemapping
- Post-processing bloom using `UnrealBloomPass`

### Advanced Shading Techniques
- Stylized metallic matcap lookup using combined view and light reflection vectors instead of view-space normals
- Hair shading: a smoothstep over Half-Lambert, with WuWa's `ShadowProcess` and `ShadowWidth` setting position and transition width, plus HM.g and shadow offset parameters shifting the shadow edge
- Main texture alpha multiplies in a solid shadow
- Hair highlights: three bands positioned by HN.g and shifted by camera pitch and grazing angle, with colors from a ramp
- Masking using HM.r or HM.b and rim, with strength blending from `HighlightColorIntensity` in light and `_Dark` in shadow
- `ScaleArea` adjusts band width and sharpness based on viewing angle, with a minimum threshold of `Scale`
- Noise layers sampled along HN.r distort band boundaries with offset parameters
- Eye depth using view-dependent, EM-masked UV displacement
- Subsurface scattering with a light-to-shadow transition band featuring separate colors for skin and non-skin regions

## 🚀 Availability
- Assets are downloaded on the first visit.
- Once cached, pages load in 1–2 seconds on PC.
- Implementation details are available in `src/` and `shaders/` directories.

## 💡 Example Characters
The shader has been applied to characters including:
- Denia's Legs (Three.js Anime Shader)
- Shorekeeper's Butterfly (Three.js / GLSL Anime Shader)

#Three.js #GLSL #Shader #Anime #WebGL

---

*Source: [ZaneAtega/Three-js-Anime-Shader](https://github.com/ZaneAtega/Three-js-Anime-Shader)*
