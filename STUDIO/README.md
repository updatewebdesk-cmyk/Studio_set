# 3D Studio Room

Interactive WebGL 3D interview studio room built with Three.js.

## Features

- **Camera presets & free orbit**: Drag to look around, scroll or pinch to zoom, right-drag (or Shift+drag) to pan, and use arrow keys / `+` / `-` for keyboard navigation.
- **Lighting modes**: Switch between `Evening`, `Daylight`, and `Night`, plus toggle the tripod floor lamp.
- **Set props**: Toggle the `Host chair` on or off.
- **Depth blur**: Real-time post-processing depth-of-field blur slider.
- **1920 × 1080 PNG export**: Save a full-HD still directly from the browser (`Save 1920 × 1080`).
- **Shareable URL state**: Camera preset, lighting, lamp, host chair, and blur settings sync to the URL hash.
- **Clean / Fullscreen mode**: Press `Hide controls` (or `H`) to hide the control bar; press `Esc` or `Show controls` to restore.

## Hosting on GitHub Pages

1. Initialize Git in this folder, commit the files, and push to a GitHub repository.
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your default branch (`main`) and `/ (root)`, then click **Save**.
4. GitHub Pages will serve `index.html` at `https://<username>.github.io/<repository>/`.

## Local Preview

Open `index.html` with any static file server, for example:

```bash
npx serve .
```
