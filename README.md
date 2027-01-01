# Rooftop Runner — Day 05 · 30 Days, 30 Builds

A pixel-art endless runner you control with your fingers or your whole body.

## Run it (Mac)

```bash
cd ~/coding-playground/30-days-30-builds/day-05-rooftop-runner
python3 -m http.server 8000
```

Open **http://localhost:8000** in Chrome. The camera only works on `localhost` or `https`, which is why it runs through this tiny server instead of double-clicking the file.

## Play

| | Keyboard / touch | Finger mode (press **H**) | Body mode (press **C**) |
|---|---|---|---|
| Jump | Space / ↑ / tap | Pinch thumb + index | Jump in real life |
| Duck | ↓ / swipe down | Close your fist | Crouch |
| Grapple | Tap again in the air | Open, then pinch again in the air | Jump again in the air |
| Recalibrate | | | **R** |

**Finger mode:** press **H**, allow the camera, and hold one hand up about 40–60 cm from the laptop. A line joins your thumb and index finger, and it turns green when the pinch counts.

**Camera mode:** press **C**, allow the camera, stand back so your shoulders are visible, then stand still for about 1.5 s while it calibrates. The bar under the preview turns green when you jump and red when you crouch.

## How it works

- **Game:** a 320×180 canvas scaled up with smoothing off for crisp pixels. The hero is drawn from text grids where each letter is a colour.
- **Finger control:** MediaPipe Hands tracks 21 points per hand. A pinch is thumb tip to index tip closer than 0.35× your hand size (wrist to middle knuckle), so it works near or far from the camera. A fist is all four fingertips closer to the wrist than their middle joints.
- **Body control:** MediaPipe Pose tracks your shoulders. Your standing height is the baseline. Shoulders rising more than 0.3× your shoulder width = jump; dropping more than 0.4× = duck. Measuring against shoulder width means it works at any distance from the camera.

## Filming tips

- Finger mode: film over your shoulder so your hand and the screen are in the same shot.

- Put the laptop on a table, and stand 2–3 m back with your whole upper body in frame.
- Film from behind so the screen and your jumps are in one shot.
- Light your body from the front.
