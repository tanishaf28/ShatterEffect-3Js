# 💎 SHATTER 💥

A Three.js toy that turns 3D text into glass... then **smashes it to pieces** with one click, and watches it pull itself back together like nothing happened.

```
   C O D E D E X
        ↓ click
    .  ·  ⋄  ·  .
  ·   💥💥💥💥💥   ·
    .  ·  ⋄  ·  .
        ↓ 1.8s
   C O D E D E X
```

## ⚡ The two flavors

| | [index.html](index.html) | [sound.html](sound.html) |
|---|---|---|
| Vibe | clean, silent, minimal | full glass-breaking sensory experience |
| Text | `CODEDEX` | `SHATTER` |
| Audio | 🔇 none | 🔊 fully synthesized, zero audio files |

**sound.html** doesn't play a single recorded sample. Every sound is built from raw oscillators and noise buffers, on the fly, in the browser:

- 🔪 **Crack**: a burst of filtered white noise, sharp and brittle
- ✨ **Tinkle**: ~28 tiny sine pings raining down at random pitches, like shards skittering across a floor
- 🥁 **Thud**: a sine wave diving from 180Hz to 40Hz for that low, physical *whomp*
- 🎵 **Reassemble chime**: a clean rising arpeggio (C5 → E5 → G5 → C6) with a touch of delay-feedback shimmer when the text snaps back

## 🛠️ How the magic actually happens

### Setting the stage
A `PerspectiveCamera`, a couple of moody blue `PointLight`s, an `AmbientLight`, and a drifting starfield of 1000 points scattered through space. Dark background, cool tones, glassy vibes.

### Forging the glass letters
`FontLoader` grabs a typeface, `TextGeometry` extrudes it into beveled 3D letters, and the geometry gets recentered so it floats dead-center on screen. It's drawn twice: once as a translucent `MeshPhongMaterial` "glass" mesh, and once as a ghostly wireframe overlay for that subtle crack-line texture.

### 💥 The shatter itself
This is the cool part. `TextGeometry` stores its vertices unindexed, which means **every 3 vertices are literally one triangle of the letter mesh.** `shatter()` walks through them in threes, grabs each triangle's 3 corners, finds its centroid, and spins it off into its own tiny `Mesh`, a single shard of glass with its own random color, opacity, spin axis, and launch velocity pointing outward from the text's center. The original text doesn't get destroyed, it just goes invisible while ~hundreds of shards fly free.

### 🌀 Keeping it alive
The `animate()` loop runs every single frame. Mid-shatter, it nudges every shard forward by its velocity, spins it on its random axis, applies drag so things slow down naturally, and fades the opacity toward nothing. At rest, the intact text gets a slow idle sway plus a bit of mouse-driven parallax tilt, so it never feels static.

### 🧩 Snapping back
1.8 seconds after the boom, `reassemble()` sweeps in: every shard gets disposed, the array gets wiped, and the original (still fully intact, just hidden) text mesh fades back into view. The "reassembly" is really a reveal, not a literal puzzle solve, but it reads as magic.

### 🔊 Building sound from nothing
`sound.html` lazily spins up one shared `AudioContext` on first click (browsers require a user gesture before audio can play). From there, every effect is hand-built from `OscillatorNode`s, noise buffers, and filters, with a tiny `makeGain()` helper providing the attack/release envelope so nothing clicks or pops. No `.mp3`, no `.wav`, just math making noise.

## 🚀 Run it

No build, no install, no server. Just open the file:

- `index.html` → quiet glass smashing
- `sound.html` → glass smashing **with crunch** (click once to wake up the audio engine, then go wild)
