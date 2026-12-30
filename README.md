# Expression Studio

[**Try the live demo ↗**](https://expression-studio-two.vercel.app/)

An experiment by [**Burconsult**](https://x.com/burconsult). How much expression can you get from a single portrait using Google MediaPipe and WebGL?

[![Expression Studio showing a smile and a 12° head turn](docs/studio.jpg)](https://expression-studio-two.vercel.app/)

Choose one of seven demo portraits or open a front-facing photo with a relaxed expression. Try a preset, wink, move the eyes or steer the head. Hold **Shift** while dragging the brow slider to raise one side. On a phone, turn the screen sideways to put the controls beside the portrait.

## Make a portrait speak

- **Speak** (`S`) turns English text into speech. Choose **Download & enable voice**, pick a voice and try **P, B, M & F**. Select **Generate & Speak** to hear the result. Reopen **Speak** and expand **Fine-tune lip sync & motion** to adjust lip movement, timing or head motion. **Apply & Replay** reuses the current audio while the text, voice and speed stay the same. At 0% head motion the eyes still blink.
- **Talk** (`M`) animates the mouth from your microphone. Adjust **Gate** so the meter stays below the threshold in a quiet room. Add **Live** (`C`) for webcam expressions and head movement. Look straight ahead with a relaxed face while the camera calibrates.
- **Upload audio** (`A`) or drop a speech recording onto the preview. The browser decodes the file and estimates mouth movements. Supported formats depend on the browser.

**Record** (`R`) captures up to 10 seconds of manual or camera motion, or 30 seconds with **Talk** active. Generated speech and audio files use the first 30 seconds. A new recording, generated line or audio file replaces the current take. **Play** stops live inputs. Switch portraits to try the same take on another face. **Export** (`E`) saves MP4 or WebM with the take’s audio when the browser supports it. Keep the tab visible during export.

## How it works

Google’s [MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker) finds 478 points. For live capture it also supplies expression scores and head pose. The [Image Segmenter](https://developers.google.com/edge/mediapipe/solutions/vision/image_segmenter) helps separate hair, skin and background. WebGL draws the photograph over a mesh and animates the jaw, lips, tongue, eyes and head.

Typed speech, audio files and microphone input add small head turns, nods and blinks. The animation favors quieter moments for blinks. With **Live** enabled, your own head movements and blinks take over while your face is in view.

Web Audio handles microphone input and uploaded recordings. It measures volume and frequency changes to estimate mouth shapes. The **Speak** panel offers two optional downloads.

- **Text to speech** uses Kokoro-82M via HeadTTS. The quantized model is about 92 MB, plus the speech engine and voice files. The animation blends timed mouth shapes, bringing the lips together for P, B and M and tucking the lower lip for F and V. If timing data is missing, the app estimates movement from the sound.
- **Microphone lip sync** uses HeadAudio to recognize 15 mouth shapes. The acoustic model is about 35 KB. With **Talk** active, choose **Calibrate room** and stay quiet for two seconds.

Switch to **Mesh** or **Points** to see the fit. A single photo leaves parts of the head hidden, so the renderer estimates what appears around the ears and hair during a turn. Glasses and busy backgrounds can still show distortion.

## Run locally

Serve the folder with `python3 -m http.server 8000 --bind 127.0.0.1` and open [localhost](http://127.0.0.1:8000/) in a WebGL-capable browser. Use localhost or HTTPS for camera and microphone access. The portraits are embedded in [index.html](index.html). You’ll need an internet connection for MediaPipe and any optional models you enable. No build step or API key is required.

Photos, typed text and recordings are processed in the browser. Export a take before reloading the page to keep it.
