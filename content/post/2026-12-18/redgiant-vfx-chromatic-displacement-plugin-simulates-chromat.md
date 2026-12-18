---
title: "Redgiant Vfx Chromatic Displacement Plugin Simulates Chromatic Aberration and Lens Dispersion"
slug: "redgiant-vfx-chromatic-displacement-plugin-simulates-chromatic-aberration-and-lens-dispersion"
description: "Redgiant Vfx Chromatic Displacement is a plugin designed to bend pixels along displacement maps to simulate chromatic aberration and lens dispersion."
date: 2026-12-18T18:32:31+05:30
tags: [VFX, RedGiant, ChromaticDisplacement, VideoEditing]
categories: ["AI", "Visual Effects", "Video Editing", "Software Tools"]
image: "https://avatars.githubusercontent.com/u/366173371?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Redgiant Vfx Chromatic Displacement Plugin Simulates Chromatic Aberration and Lens Dispersion

Redgiant Vfx Chromatic Displacement is a plugin designed to bend pixels along displacement maps to simulate chromatic aberration and lens dispersion.

## 🧩 How it works
To use the plugin, users can click **File > Import Footage** to select a clip, then apply the effect from the **Effects > Redgiant > Chromatic Displacement** menu. Once loaded, users can choose a gradient, noise preset, or grayscale image from the layer picker in the **Displacement Map** slot, or open the Map Editor to paint a radial gradient for a custom dispersion map. Users then tune the red, green, and blue offsets per channel.

## ⚙️ Key details
* **Channel Routing:** The red channel holds the horizontal offset, the green channel holds the vertical offset, and the blue channel can be reassigned to either axis in the channel routing dropdown.
* **Adjustments & Rendering:** Users can press **Space** to preview, drag the **Dispersion Amount** slider, and click **Apply** to render the effect with a live fringing preview and displacement falloff.
* **Resolution & Scaling:** The plugin renders at the set preview resolution of the composition, and the dispersion scales with the output size.
* **Alpha Channel Support:** Users can add a mask or alpha channel before the effect and enable the **Use Alpha** switch in the dispersion panel.
* **Workflow Features:** The plugin supports storing tuned chromatic values as a preset for reuse across shots, as well as exporting a render comparison to A/B the original and displaced frames side-by-side.

*Note: Feature availability may vary by plugin version and host application.*

#VFX #RedGiant #ChromaticDisplacement #VideoEditing

---

*Source: [owllogicsoft/redgiant-vfx-chromatic-displacement](https://github.com/owllogicsoft/redgiant-vfx-chromatic-displacement)*
