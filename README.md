# clickandsay-threejs-example

A small Three.js scene (a housing, a shaft and a gear, with orbit controls) with the ClickAndSay feedback widget installed on it. It shows how feedback pins attach to a part of a 3D scene instead of to a flat canvas.

![A pin on the gear](docs/pin.png)
![The same pin after orbiting: it moved with the gear](docs/pin-after-orbit.png)

Both screenshots come from a headless Chrome run of this repo. The pin sits on the gear in the first one; after the camera orbits, the gear moved 78 px on screen and the pin moved with it.

## Install

You need a ClickAndSay project. Sign up at [clickandsay.com](https://clickandsay.com), create a project and copy its feedback link from the dashboard. The project key is the `feedback` value in that link. In this README it is written as `YOUR_PROJECT_KEY`; this repo contains no real key.

The widget is one script tag, the same as on any site:

```html
<!-- the scene adapter: a plain script, no build step -->
<script src="https://clickandsay.com/fx-three-adapter.js"></script>

<!-- ...your scene code, see below... -->

<!-- the ClickAndSay widget, before </body> -->
<script src="https://clickandsay.com/client.js" defer></script>
```

It stays dormant until you open a page of your site with `?feedback=YOUR_PROJECT_KEY` on the end (the project only accepts reports from the sites you allowed in it). Then the feedback button appears.

For a 3D scene there is one extra step, because a `<canvas>` has no elements for the widget to point at. You hand the widget your scene:

```js
requestAnimationFrame(() => FXScene.attach({ scene, camera, renderer, controls, THREE }));
```
Call it once the renderer, scene, camera and controls exist. That is the whole integration.

## How pins stick to 3D parts

Without the adapter, a click on a canvas is stored as a position inside the canvas rectangle, and the screenshot shows the canvas blank. With the adapter attached:

- A click is raycast into the scene. The report stores the name of the part that was hit (here `gear`) and the 3D point on it, not a screen position. Parts need a `name` for this.
- The pin is re-projected from that 3D point, so it stays on the part when the camera orbits.
- The report also stores the camera pose. After a reload the pin comes back, and "Show me" moves the camera back to the pose the reporter had.
- The screenshot that is sent includes the rendered canvas (the adapter renders a frame on demand, so the renderer does not need `preserveDrawingBuffer`).

The adapter is a plain script served from clickandsay.com. It works with Three.js scenes; it is not a general 3D integration.

## What was measured

In headless Chrome (SwiftShader, 1280x900) with the backend stubbed out: the pin on the gear reported part `gear`; after orbiting 0.7 rad the pin was 0 px away from the part's real projected position; the pin was restored after a reload and "Show me" returned the camera pose; the screenshot's canvas region has real content (luminance std 25.7, a blank canvas reads 0). Not tested: devices with a pixel ratio above 1, mobile, other browsers. `docs/sent-screenshot.jpg` is the screenshot the widget submitted in that run.

## Run locally

No build step and no install. Serve the folder with any static server and open it:

```sh
python -m http.server 8000
# then open http://localhost:8000/?feedback=YOUR_PROJECT_KEY
```
Three.js is loaded from jsdelivr through an import map, pinned to `three@0.187.0`, so you need a network connection.

## Contact

- ClickAndSay: [hello@clickandsay.com](mailto:hello@clickandsay.com)
- Wild Digital Moments (the studio behind ClickAndSay): [studio@wilddigitalmoments.com](mailto:studio@wilddigitalmoments.com)

## License

The example code in this repository is MIT licensed (see `LICENSE`). The ClickAndSay service and its widget (`client.js`) are not MIT and are not part of this repository; they are loaded from [clickandsay.com](https://clickandsay.com) under that service's own terms.
