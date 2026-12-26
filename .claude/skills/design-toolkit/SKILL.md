---
name: design-toolkit
description: "Chooses and installs the right design resource for a UI, landing page, motion, texture, shader, map or 3D task. Covers shadcn/ui, Canvas UI, Liquid Glass, Looseleaf, GSAP, Tegaki, Hairline, ascii.rest, css-doodle, Spectral.js, GLSL Studies, MapToPoster, Three.js, Cloud Lab, and 134 brand DESIGN.md references. Use when starting frontend or visual work, picking a component or animation library, or when the user names one of these tools or asks for a look 'like Stripe/Linear/Apple'."
---

# Design toolkit

Pick what the brief needs. One or two of these per page is plenty; stacking effects is its own kind of slop.

## Workflow

1. Direction: use `impeccable` for new or redesigned surfaces, `unslop` for fixing an existing AI-looking screen. Do not run both on the same pass: their rules overlap and can conflict.
2. Reference (optional): read one file in `design-md/<brand>.md`. Learn from its structure, scale and rhythm. Do not reproduce a brand's identity, logo or proprietary fonts in someone else's product.
3. Add libraries from the table only when the design calls for them, in the project that has the frontend.
4. Render, screenshot at desktop and mobile widths, and check `prefers-reduced-motion` and contrast.

## Has its own skill

| Need | Skill |
|---|---|
| Apple-style dimensioned spec sheet of a component, and its film | `dimensional-drawing`, `dimensional-drawing-motion` |
| Refracting glass controls (React 19, Tailwind 4) | `liquid-glass` |
| Timeline, scroll, SVG and text animation | `gsap-core` and the other `gsap-*` skills |
| Isometric line figures that answer the pointer | `hairline-create`, `hairline-adopt` |
| Animated ASCII art | `ascii-rest` |
| Pixel art scenes and games | `pixelcore` |
| Isometric illustration of machines and systems | `anatomy` |

## Libraries

| Tool | Use for | Get it |
|---|---|---|
| shadcn/ui | Accessible React base components | `npx shadcn@latest init`, then `npx shadcn@latest add button` |
| Canvas UI | WebGL effects over real HTML | `npx shadcn@latest add @canvas-ui/liquid-react` (source: github.com/DavidHDev/canvas-ui) |
| Looseleaf | Hand-drawn paper look for shadcn | add `"registries": {"@looseleaf": "https://kevintngo.github.io/looseleaf/r/{name}.json"}` to `components.json`, then `npx shadcn@latest add @looseleaf/button` |
| Tegaki | Handwriting that draws itself | `npm install tegaki`, or `npx tegaki "text"` for an SVG |
| Hairline | Ready figures | `npm install @lucasmarkes/hairline` (the unscoped `hairline` package is unrelated) |
| css-doodle | Generative CSS patterns | `npm install css-doodle` |
| Spectral.js | Paint-like colour mixing | `npm install spectral.js` |
| Three.js | 3D | `npm install three` |
| GLSL Studies | Shader source to adapt (WebGL2) | sparse clone, below |
| Cloud Lab | Volumetric clouds (WebGL2) | clone `lovisdotio/cloud-lab`, copy `engine/` |
| MapToPoster | City map posters (Python) | clone `originalankur/maptoposter`, `uv run ./create_map_poster.py --city "Seoul" --country "South Korea"`; needs OpenStreetMap network access |

GLSL Studies is about 450 MB whole, so fetch one collection:

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/gokayfem/glsl-studies
git -C glsl-studies sparse-checkout set liquids common
```

## Licences to respect

- Canvas UI: MIT + Commons Clause. Fine inside a product; never resell or redistribute the components themselves.
- GSAP: its own "no charge" licence, not MIT. See gsap.com/standard-license.
- css-doodle: MPL-2.0. unslop: CC BY 4.0, keep the credit.
