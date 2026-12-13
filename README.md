# 3DLogoLab Studio

A browser based 3D logo creator. Turn text or an image into an extruded, styled 3D logo, preview it in an interactive studio, animate it, and export it for use in other projects.

## Features

- **Text to 3D:** Enter a short logo name, choose from eight fonts, adjust letter spacing, or load a custom TTF, OTF, or WOFF font.
- **Image and SVG to 3D:** Import SVG, PNG, JPG, or WebP artwork. Raster images include trace threshold and invert controls. Try the built in hexagon, thunderbolt, and crown presets.
- **Shape controls:** Set extrusion depth, bevel size and smoothness, and overall scale.
- **Materials and lighting:** Choose preset metal and decorative materials, tune the PBR surface, add texture maps, adjust the studio lighting, and pick a backdrop or transparent background.
- **Interactive preview:** Orbit the camera, choose front, isometric, side, and top views, and reset or recenter the model.
- **Animation:** Preview static/orbit, turntable, pendulum, float, tilt/pulse, and figure eight motion. Adjust speed and amplitude.
- **Export:** Save still images as PNG or WebP, record WebM video loops, or export models as GLB, glTF, OBJ, or STL.

## Run locally

This is a single page app. Save the HTML as `index.html`, then serve the folder with any local static web server. Open the local URL in a modern browser with WebGL enabled.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

The page loads libraries, icons, and fonts from public CDNs, so an internet connection is needed. Opening the HTML directly as a `file://` URL may prevent its JavaScript modules from loading; use a local web server instead.

## Usage

1. Enter text or switch to **Image / SVG to 3D** and load artwork or choose a preset.
2. Adjust the geometry, material, backdrop, and lighting in the side panels.
3. Drag in the preview to orbit the camera, or choose a camera preset.
4. Select an animation and tune its speed and amplitude.
5. Open **Export** and choose an image, video, or 3D model format.

## Built with

- HTML, CSS, and vanilla JavaScript
- [Three.js](https://threejs.org/) for the 3D scene and rendering
- [opentype.js](https://github.com/opentypejs/opentype.js) for font outlines
- Tailwind CSS, Lucide icons, and Google Fonts

## Browser support

Use a current desktop browser with WebGL support. Export options can vary with browser support, available graphics hardware, and the selected format. WebM recording uses the browser's `MediaRecorder` API.

## License

No license is specified yet. Add a `LICENSE` file before publishing if you want to grant others clear permission to use, modify, or redistribute the project.
