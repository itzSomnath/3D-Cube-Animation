# 3D Cube – GSAP Text Animation

A tower of twenty spinning 3D text cubes, animated entirely in code with GSAP.

**Live demo:** https://itzsomnath.github.io/3D-Cube-Animation/

## Overview

One four-faced text cube is built with CSS 3D transforms, then cloned into a stack of twenty. Each cube runs its own GSAP timeline, offset slightly from the one above it, so the whole tower twists like a wave while the tray sways, scales and rotates.

## Features

- Twenty cloned 3D cubes, each with its own looping timeline
- Staggered progress offsets that turn the stack into a wave
- Face colours shift with the rotation to fake lighting
- Scales to fit any window height

## How it works

`gsap.set` places the four faces around a shared 3D origin. Every cube gets a `gsap.timeline({ repeat: -1, yoyo: true })` that rotates it from −90° to 90° and tweens its face colours in HSL; `.progress(i / n)` offsets each cube. A second timeline sways, rotates and scales the whole tray.

## Built with

- HTML
- CSS 3D transforms
- JavaScript
- [GSAP 3](https://gsap.com/)

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
3D-Cube-Animation/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
