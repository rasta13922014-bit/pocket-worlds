# Pocket Worlds

A small browser-based 3D town prototype. It runs directly from this folder with Python's built-in static server; there are no project dependencies to install. Three.js is loaded from jsDelivr, so an internet connection is required.

## Run locally

```sh
cd pocket-worlds
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a WebGL-capable browser. Serve the page over HTTP rather than opening `index.html` as a `file://` URL, because browser module imports are restricted for local files.

Use WASD or the arrow keys to move, click the game to look around with the mouse, press E near a building to interact, and hold Shift to run. On small screens, use the on-screen movement controls. Game progress is saved in the browser's local storage.

## Publish with GitHub Pages

The repository includes a GitHub Actions deployment workflow. Enable Pages once in the repository's **Settings → Pages** by selecting **GitHub Actions** as the build source, then run the **Deploy to GitHub Pages** workflow from the Actions tab. This session's GitHub integration cannot change the Pages repository setting.
