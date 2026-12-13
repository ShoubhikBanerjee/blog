---
title: "svg-verlet.js: Verlet Physics for SVG in TypeScript"
slug: "svg-verlet-js-verlet-physics-for-svg-in-typescript"
description: "A new physics library for SVG files has been released, written in TypeScript. This library implements portions of the SVG specification and uses a Verlet integration method, though the author notes..."
date: 2026-12-13T22:07:43+05:30
tags: [TypeScript, SVG, Physics, Verlet, WebDev]
categories: ["AI", "Web Development", "Graphics", "Physics Simulation", "Open Source"]
image: "https://avatars.githubusercontent.com/u/138614?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# svg-verlet.js: Verlet Physics for SVG in TypeScript

A new physics library for SVG files has been released, written in TypeScript. This library implements portions of the SVG specification and uses a Verlet integration method, though the author notes there are still many holes in the implementation and recommends using included SVG files as a rough guide for what will work.

## 🧩 How it works
The library is designed around the idea that an open-source vector format is supported by most browsers, is easy for designers to lay out, and looks great on high-density screens. Currently, all rendering is done by manipulating SVG elements on the stage. The author briefly explored a Paper.js renderer for Canvas performance on mobile but abandoned the experiment, unsure if the library was too heavy or if the code quality was insufficient.

The physics simulation relies on unlocked points, which can be manipulated through various plugins:

- **MousePull**: Attracts points to mouse or touch input.
- **Gravity**: Applies a constant directional force to unlocked points.
- **Wind**: Applies a force field based on Perlin noise.
- **NoiseWarp**: Offsets points with a Perlin noise field.
- **StatWrapper**: Displays frame timing using the included `stats.js`.

## ⚙️ Key details
Setting up the project is not the easiest task, and later versions might fix this. For now, users are recommended to use an existing example page as a template. The build process checks TypeScript in `src/` and generates `www/js/svgVerlet.js` and `www/js/svgVerlet-min.js`. Developers can run `npm run typecheck` to check types without rebuilding or `npm run watch` to rebuild the readable bundle on save.

When bundling a TypeScript entry point within the repository, classes can be imported directly from `src/`. For HTML demos, jQuery is loaded on the page, and an inline SVG is placed inside `#container`. The demos load `www/js/svgVerlet.js` as a classic script after jQuery, exposing browser globals such as `svg.Scene`, `plugins.Gravity`, and `examples.ColorSvgScene`. If using `plugins.StatWrapper`, `stats.js` must be included. The `www/` directory should be served over HTTP to allow external SVG examples to load their assets. Samples can be opened under `http://localhost:8000/examples/`, such as the External SVG example.

| Plugin | Description |
| :--- | :--- |
| MousePull | Attracts points to mouse or touch input |
| Gravity | Applies a constant directional force to unlocked points |
| Wind | Applies a force field based on Perlin noise |
| NoiseWarp | Offsets points with a Perlin noise field |
| StatWrapper | Displays frame timing using `stats.js` |

## 🚀 Availability
Users can select any preview to open an interactive demo or visit the demo gallery at `https://miketucker.github.io/svg-verlet.js/`. The repository is open-source, and commands are run from the repository root.

#TypeScript #SVG #Physics #Verlet #WebDev

---

*Source: [miketucker/svg-verlet.js](https://github.com/miketucker/svg-verlet.js)*
