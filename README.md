# Vidio Short Kit

**Audio in. Finished vertical short out.**

Vidio Short Kit is a self-contained, GPU-free pipeline for producing polished vertical short-form video at **1080 × 1920, 30 fps**. It composes 2D bean-head character cards inside a cel-shaded, ink-outlined, and hand-painted 3D world — rendered with **Three.js r160** inside **Headless Chromium** (SwiftShader WebGL) — then layers a procedurally synthesized music bed and frame-synced sound effects on top.

No Remotion. No dedicated GPU. No compromises.

> A complete reference project — *"The Soldier Who Never Left"* (19.72 s / 592 frames) — ships in `example/soldier/` to demonstrate every step of the workflow.

---

## Highlights

| | |
|---|---|
| 🎬 **GPU-free rendering** | Runs headlessly on SwiftShader WebGL — ideal for CI runners, containers, and modest laptops alike. |
| 🎨 **Handcrafted visual language** | Custom ink-outline shader, depth-of-field blur, cel shading, and a full color grade in a single pass. |
| 🧱 **Deterministic art** | Seeded Canvas2D texture generators (wood, stone, moss, and more) guarantee frame-perfect reproducibility across machines. |
| 🎞 **Frame-synced audio** | Procedurally synthesized music and SFX locked to the exact frame index, auto-ducked beneath the voiceover. |
| 🛠 **End-to-end CLI toolkit** | Scaffold, time, render, master, and QA — every step is scripted, reproducible, and CI-friendly. |

---

## Repository Structure

```text
Vidio-short-kit/
├── engine/                  # 3D renderer, shaders, procedural textures, and animation helpers
│   ├── index.html           # 1080×1920 canvas host, error trap, and ES module entrypoint
│   ├── main.js              # Three.js r160 scene, 3D world, ink-outline shader, DoF blur & color grade
│   ├── paint.js             # Deterministic seeded Canvas2D texture generators (wood, stone, moss, etc.)
│   ├── roman.js             # Roman-era character designs, expressions, poses & 2D FX (extends toonbase.js)
│   └── motion.js            # Spline camera interpolation, easing curves, idle bob, blink & walk cycles
├── example/
│   └── soldier/             # Complete worked example: "The Soldier Who Never Left" (19.72 s / 592 frames)
│       ├── story.js         # Shot list, lighting presets, camera keyframes, DoF, world state & actors
│       ├── audio.py         # Procedural music bed, frame-synced SFX synthesis & voice auto-ducking
│       └── stills.jpg       # Reference contact sheet of key rendered frames
├── tools/                   # CLI workflow scripts
│   ├── setup.sh             # Project scaffolder & dependency fetcher (Three.js r160 + toon.ts)
│   ├── timing.py            # Word and phrase timestamp generator (Whisper or FFmpeg silence alignment)
│   ├── render.mjs           # Headless Chromium frame renderer via Playwright
│   ├── sheet.py             # Contact-sheet generator for rendered still frames
│   └── finish.sh            # Loudness normalization (-14 LUFS), H.264 MP4 encoding & automated QA
└── README.md
```

---

## Installation

### 1. Get the Kit

Extract `Vidio-short-kit.zip` (or clone the repository), then enter the root directory:

```bash
unzip Vidio-short-kit.zip
cd Vidio-short-kit
```

> **Windows users:** `tools/setup.sh` and `tools/finish.sh` require a POSIX shell (`bash`, `tar`, `/tmp`, and symlinks). Run every command inside **WSL2 (Ubuntu)** rather than PowerShell or CMD.

### 2. Install Core System Tools

You need **Node.js ≥ 22.13** (for the native `module.stripTypeScriptTypes` used by `setup.sh`), **Python 3**, **FFmpeg / FFprobe**, and **Git**.

**Ubuntu / Debian / WSL2**

```bash
sudo apt update
sudo apt install -y curl git ffmpeg python3 python3-pip
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

**macOS (Homebrew)**

```bash
brew install node python ffmpeg git
```

### 3. Install Playwright & Headless Chromium

`setup.sh` symlinks the global `playwright` package into every new project at `$(npm root -g)/playwright`. Install both the package globally and the Chromium binary:

```bash
npm install -g playwright
npx playwright install chromium
```

On Ubuntu / Debian / WSL2, also install Chromium's required OS shared libraries:

```bash
sudo npx playwright install-deps chromium
```

### 4. Install Python Packages

Install `numpy` (used by `audio.py`) and `pillow` (used by `sheet.py`):

```bash
python3 -m pip install --upgrade pip
python3 -m pip install numpy pillow
```

*Optional:* install `faster-whisper` or `openai-whisper` if you want `timing.py` to transcribe audio automatically — no `script.txt` required:

```bash
python3 -m pip install faster-whisper
```

### 5. Verify Your Environment

Confirm that every required binary and package is reachable:

```bash
node -v
ffmpeg -version | head -n 1
python3 -c "import numpy, PIL; print('Python dependencies OK')"
ls "$(npm root -g)/playwright" >/dev/null && echo "Global Playwright OK"
```

---

## End-to-End Workflow

### 1. Scaffold a New Project

Run `tools/setup.sh` from the **Vidio-short-kit root directory**, then copy `tools/finish.sh` into the new project folder (`setup.sh` copies `.mjs` and `.py` tools automatically, so copying `finish.sh` ensures the final encoding script lives locally):

```bash
bash tools/setup.sh ~/shorts/my-short
cp tools/finish.sh ~/shorts/my-short/
cd ~/shorts/my-short
```

> **Note:** Internet access is required on the first `setup.sh` run so it can fetch `three@0.160.0` and `toon.ts` from `mromidev/claude-animated-shorts`. Verify that `web/lib/three.module.js` and `web/toon.js` exist and are non-empty.

This creates the following workspace:

- `web/` — engine files (`index.html`, `main.js`, `motion.js`, `paint.js`, `roman.js`, `story.js`, `toonbase.js`, `toon.js`, and `lib/three.module.js`).
- `work/` — output folder for `words.json` and `phrases.json`.
- `stills/` — output folder for preview frames and contact sheets.
- `out/` — output folder for the final `.mp4` and the QA contact sheet.
- `audio.py`, `render.mjs`, `sheet.py`, `timing.py`, and `finish.sh`.

### 2. Prepare Voiceover Audio & Script

Place your narration audio in the project root as `voice.mp3` (expected by `audio.py`), then create a plain-text transcript as `script.txt`:

```text
A Roman soldier stood guard at a bridge for 30 years, refusing to leave his post.
Even when the empire collapsed, he stayed.
```

### 3. Generate Word & Phrase Timings

Run `timing.py` to map spoken phrases and individual words to exact timestamps and 30-fps frame numbers:

```bash
python3 timing.py voice.mp3 script.txt --out work
```

- If `faster-whisper` or `openai-whisper` is installed, `script.txt` is optional.
- If neither Whisper package is installed, `script.txt` is required so `timing.py` can align syllable counts against FFmpeg `silencedetect` speech segments.

Note the printed `frames30` value (for example, `592` frames for a 19.72 s voiceover), then inspect `work/phrases.json` to verify phrase boundaries.

### 4. Author Shots, Cameras & Characters

Edit `web/story.js` (pre-populated with the *"The Soldier Who Never Left"* example) to match your narration timing:

- **Total frame count.** Update `export const TOTAL = <frames30>;`. Frame indices are 0-based (`0` to `TOTAL - 1`).
- **Shots** (`SHOTS`). Map each narrative beat to start/end frame ranges (`a`, `b`) and a lighting preset (`day` or `golden`).
- **Cameras & lens** (`LIGHTS`, `CAMS`, `camAt`, `dofAt`). Set camera positions, look targets, `fov`, roll, screen flashes (`flash`), impact shakes (`KICKS`), and depth-of-field (`focus`, `cinf`). Motion helpers (`M`, `camFromKeys`, `idle`, `blinkAt`, `walk`, `q`) can be imported from `./motion.js`.
- **World, cast & FX** (`worldAt`, `actorsAt`, `fxAt`). Control world transitions (`collapse`, `banner`, `old`, `braceFall`, `helmet`), 2D character cards (`T.romanFront` with `OUTFITS` presets: `legion`, `old`, `toga`, `civA`, `civB`, `civC`, `workA`, `workB`), expressions (`neutral`, `stern`, `stubborn`, `squint`, `snore`, `shock`, `laugh`, `grin`), arm poses (`spear`, `shield`, `point`, `reach`, `cheek`, etc.), and 2D effects (`fxLeaf`, `fxDust`, `fxZ`, `fxDrip`).
- **Rebuild `toon.js` after character edits.** `main.js` imports `./toon.js` rather than `roman.js` directly — so every time you edit `web/roman.js`, rebuild `web/toon.js` **before** rendering:

  ```bash
  cat web/toonbase.js web/roman.js > web/toon.js
  ```

### 5. Preview Stills & Contact Sheet

Render sampled frames first to verify framing, lighting, ink lines, and depth-of-field blur:

```bash
# Syntax: node render.mjs <outdir> <frames: "a-b" or "1,2,3"> [step] [jpeg_quality]
node render.mjs stills/preview 0-591 30 0.90

# Stitch preview frames into a 7-column contact sheet
python3 sheet.py stills/preview stills/preview_sheet.jpg 7
```

**Shader debug modes (optional).** Inspect the raw Normal+Depth buffer or the ink edge mask via the `HASH` environment variable:

```bash
# View Normal + Depth pass:
HASH="#nd" node render.mjs stills/debug 0,150,354

# View Ink Outline pass only:
HASH="#e" node render.mjs stills/debug 0,150,354
```

### 6. Render All Production Frames

Render every frame from `0` to `TOTAL - 1` into `frames/` — `finish.sh` expects zero-padded 4-digit filenames (`frames/f0000.jpg` … `frames/fNNNN.jpg`):

```bash
node render.mjs frames 0-591 1 0.96
```

To resume an interrupted render without overwriting completed frames:

```bash
RESUME=1 node render.mjs frames 0-591 1 0.96
```

### 7. Synthesize Music & SFX

Open `audio.py` and set `DUR` at the top of the file to match `TOTAL / 30` from `web/story.js` (e.g., `DUR = 592 / 30`). Adjust chord progressions, `MUSIC_END`, and frame-timed SFX cues (`place(sfx, ..., F(frame), gain)`).

Make sure `voice.mp3` is in the project root, then run:

```bash
python3 audio.py
```

This produces `mix_raw.wav` (48 kHz mono) with automatic envelope-follower ducking beneath the voiceover.

### 8. Encode Final Video & Run QA

Run `finish.sh` with your short's title to master the audio, encode the final vertical MP4, and run automated quality checks:

```bash
bash finish.sh "The Soldier Who Never Left"
```

`finish.sh` performs four steps automatically:

1. **Master the audio.** Normalizes `mix_raw.wav` to −14 LUFS (TP = −1.5 dBTP, LRA = 7, 48 kHz stereo) as `mix.wav`.
2. **Encode the video.** Encodes `frames/f%04d.jpg` (30 fps) + `mix.wav` into `out/The-Soldier-Who-Never-Left.mp4` (`libx264`, `-preset slow`, `-crf 17`, `yuv420p`, AAC 192 kbps, `+faststart`).
3. **Inspect the result.** Prints `ffprobe` stream info and checks for frozen frames (`freezedetect`), black frames (`blackdetect`), and EBU R128 integrated loudness.
4. **Generate the QA grid.** Produces a 10×4 visual QA sheet at `out/qa_sheet.jpg`.

---

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| `Cannot find package 'playwright'` | Playwright is not installed globally, or the `node_modules/playwright` symlink is missing. | Run `npm install -g playwright && npx playwright install chromium`, then `ln -sf "$(npm root -g)/playwright" node_modules/playwright`. |
| Empty `web/toon.js` after `setup.sh` | Node.js is older than 22.13 (`module.stripTypeScriptTypes` unavailable). | Upgrade to Node.js 22.13+ (or Node 24 LTS) and re-run `setup.sh`. |
| `NO_ASR: no whisper available...` | `timing.py` was run without `script.txt` and Whisper is not installed. | Pass your transcript file: `python3 timing.py voice.mp3 script.txt --out work`. |
| Edits in `web/roman.js` do not appear. | `web/toon.js` was not rebuilt. | Run `cat web/toonbase.js web/roman.js > web/toon.js` before rendering. |
| Audio and video lengths drift. | `DUR` in `audio.py` does not match `TOTAL / 30` in `web/story.js`. | Set `DUR = <TOTAL> / 30` in `audio.py`, then re-run `python3 audio.py` and `bash finish.sh`. |

---