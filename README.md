# Hand Slice

A fruit slicing game you play with your hands through your webcam. No controller, no install.

**Play it here: https://bbbiyeba.github.io/hand-slice/** (Chrome or Edge, allow the camera when asked)

## How to play

- **Start:** pinch your thumb and index finger and hold until the ring fills
- **Slice:** swipe your index finger fast through fruit (+1 each)
- **Combo:** slice 3 or more fruit in one swipe for a bonus
- **Grab:** pinch on a star to catch it (+5)
- **Freeze:** every fruit you slice fills the bar at the bottom. At 10, pinch and hold (or tap the bar) to slow everything down for 5 seconds
- **Avoid:** bombs. Slicing one costs a life, and so does letting fruit fall
- **Pause:** when playing with the camera, take your hand out of view and the game waits for you

You get 3 lives. No camera? The mouse works too (move to slice, click to pinch), and so does a touchscreen (swipe to slice, tap stars, touch and hold to start). It fits phones, tablets and computers, upright or sideways.

## Good to know

- Your camera video never leaves your device. The hand tracking runs in your browser. See the [privacy page](https://bbbiyeba.github.io/hand-slice/privacy.html).
- It needs an internet connection to load the hand tracking model.
- Bright light on your hands makes tracking a lot better.

## Run it locally

Open `index.html` in Chrome or Edge. If the camera is blocked, run this in the folder and open http://localhost:8000:

```
python3 -m http.server 8000
```

## Tuning

The settings are in the `CFG` block at the top of `index.html` (slice speed, pinch sensitivity, how often bombs and stars show up, how the freeze works).

## Built with

Plain HTML, canvas and JavaScript, with the fruit drawn in code. It uses [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) for the hand tracking and the [Bowlby One](https://fonts.google.com/specimen/Bowlby+One) font (license in `fonts/OFL.txt`).
