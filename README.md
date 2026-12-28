# Particle Ink

A little creative toy: draw with your mouse or finger and leave behind flowing,
glowing particle trails — like drawing with smoke or light.

## Run it

Just double-click `index.html` to open it in your browser. No build step, no
dependencies, works fully offline.

## Controls

- **Draw**: click/tap and drag on the canvas
- **1–5**: switch color palette (Aurora, Fire, Ocean, Neon, Mono)
- **F** (or the snowflake button): freeze — trails stop fading so you can build
  up a static piece, then click again to resume flowing
- **C** (or the trash button): clear the canvas
- **S** (or the download button): save the current canvas as a PNG

## How it works

Every mouse/touch move spawns a handful of particles at the cursor position,
inheriting some of the pointer's velocity plus a bit of randomness. Each frame
they drift with gentle sine-wave turbulence, slow down, shrink, and fade out.
They're drawn with additive ("lighter") blending, which is what gives the
overlapping trails their glow. A translucent black rectangle is painted over
the whole canvas each frame instead of clearing it, which is what creates the
fading trail effect (turn that off with Freeze).
