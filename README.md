# Abyss — A Night at Sea

A real-time **WebGL** simulation of a vast, unforgiving ocean at night: a storm,
driving rain, lightning, and towering Gerstner waves rendered on the GPU. A tiny
raft carries a hunched man, dwarfed and adrift in the dark.

![A lightning strike over the night sea](https://github.com/nfriscia/ocean/blob/main/.github/preview.png?raw=1)

## How to run it

It is completely self-contained — no internet, no build step, no installs.

1. Download the project (on the repo page: **Code → Download ZIP**, then unzip).
2. **Double-click `index.html`.** It opens in your browser and starts immediately.

That's it. `index.html` and `three.min.js` must stay in the same folder.

> If you prefer a local server: from the project folder run
> `python3 -m http.server 8000`, then open `http://localhost:8000`.

## Controls

- **Move the mouse** — look around the storm.
- **Click (or press any key)** — summon a lightning strike and intensify the storm.

## What's under the hood

- **GPU ocean** — a stack of Gerstner waves (big slow swells + fine chop) displaced
  in a custom vertex shader, with analytic normals, fresnel water shading, foam on
  the crests, and exponential fog for murky depth.
- **Buoyancy** — the same wave math runs on the CPU so the raft and camera ride and
  tilt to the real surface beneath them.
- **Rain** — thousands of GPU line streaks recomputed each frame in a shader.
- **Lightning** — randomly timed forked bolts that drive a real flash light,
  illuminating the 3D raft, the man, and the wave crests.
- **Three.js r134** is vendored locally as `three.min.js`.
