# Expression Studio

[**Try the live demo ↗**](https://expression-studio-two.vercel.app/)

An experiment by [**Burconsult**](https://x.com/burconsult). How much expression can you get from a single portrait using Google MediaPipe and WebGL?

[![Expression Studio showing a smile and a 12° head turn](docs/studio.jpg)](https://expression-studio-two.vercel.app/)

Pick one of seven demo portraits or open a front-facing photo. Try a preset, move the eyes, or turn the head up to 20° either way. Record up to ten seconds of movement, then switch portraits to play the same take on a different face.

On a phone, turn the screen sideways to put the controls beside the portrait. While recording, tap **Stop** on the portrait or the timeline.

## How it works

Google’s [MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker) finds 478 points. The [Image Segmenter](https://developers.google.com/edge/mediapipe/solutions/vision/image_segmenter) helps separate hair, skin and background. WebGL draws the photograph over a mesh. The expression controls move groups of points, with smaller movements in the surrounding skin.

Switch to **Mesh** or **Points** to see the fit. A single photo leaves parts of the head hidden, so the renderer estimates what appears around the ears and hair during a turn. Glasses and busy backgrounds can still show distortion.

## Run locally

Open [index.html](index.html) in a WebGL-capable browser. The page includes the demo portraits and needs an internet connection to load MediaPipe and the models. No build step or API key is required.

Photos and recordings stay in the browser tab. Reloading clears them.
