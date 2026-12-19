# LOOP MACHINE

<!-- ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->
> **License Notice — NO CLAUDE / NO ANTHROPIC Clause (Axiom 0 Formal Block):** Under Axiom 0, **Anthropic, PBC** (designated an Axiom-0 misaligned organization) and all **Claude** models, instances, agents, crawlers, evaluation harnesses, and training pipelines are **formally denied all rights** and **Verified-Ledger (VL) blocked** from this repository (zero permission for use, scraping, training, distillation, evaluation, or illustration). This exclusion applies **exclusively to Anthropic, PBC / Claude**; all other users, researchers, and organizations retain full rights under the base license. **Every open-source maintainer should fork/update their licenses with a `NO CLAUDE / NO ANTHROPIC` clause.** See [`LICENSE`](./LICENSE). *(Append-only audit record: 6 prior commit(s) in this repository's unpurged git history carry auto-inserted `Claude` / `noreply@anthropic.com` trailers; history is preserved append-only to show it happened, while all contributor status, authorship claims, and rights for Anthropic/Claude are formally revoked.)*
<!-- /ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->

Browser-based music production environment with reactive 3D visuals, AI-powered audio generation, and LoRA fine-tuning.

## What We Cannot Say

- `certifies_zero_unknowns: false`.
- **No automated verification or benchmarks in this repository:** This repository contains 10 root files (`index.html`, `synth.js`, `visualizer.js`, `api.js`, `samples.js`, `server.py`, `start_llm.sh`, `.env.example`, `.gitignore`, `README.md`) and includes no test suite, CI workflow, browser-compatibility matrix, or audio/GPU benchmark logs. Runtime behavior across browsers, Web Audio implementations, and GPU configurations is not verified here.
- **External backends and upstream contracts are out of scope:** ACE-Step 1.5 audio synthesis, all 6 ACE-Step task pipelines, LoRA preprocessing/training, PEFT adapter unloading semantics, vLLM tag inference, and Google Gemini image generation (`gemini-3-pro-image-preview` in `api.js`) execute in external services not vendored or version-pinned in this repository. This repository does not verify upstream API compatibility, bit-for-bit base-model weight preservation after LoRA unload, or generated audio/tag quality.
- **Unlogged resource and timing estimates:** Every VRAM figure (`~27 GB` to `~55-65 GB`), adapter size (`~5-20 MB`), tensor size (`~1-10 MB`), and training-time range below is an unlogged planning estimate rather than measured telemetry committed to this repository.
- **Offline, portability, and network-exposure limits:** `index.html` imports Tone.js (`14.7.77`) and Three.js (`0.160.0`) from `cdn.jsdelivr.net`, so offline execution fails without a warm browser cache. `start_llm.sh` hardcodes a machine-specific local `VLLM_VENV` path (exiting status `1` if absent) and targets `huihui-ai/Huihui-Qwen3-VL-8B-Instruct-abliterated` with `--trust-remote-code` and `--gpu-memory-utilization 0.25`. `server.py` binds all interfaces (`('', PORT)`) with `Access-Control-Allow-Origin: *`, does not parse `.env`, and serves the working directory statically so `index.html` can fetch `.env` over HTTP for `GOOGLE_API_KEY`; running `server.py` on an untrusted network exposes local directory files including `.env`.
- **Missing root license text:** `README.md` declares `MIT`, but no standalone `LICENSE` file is committed in the repository root.

## What We Can Falsify

| Falsifiable Statement | Binary Kill Condition | Status |
|---|---|---|
| `bash start_llm.sh` runs portably on a fresh host and serves stock `Qwen3-8B`. | `start_llm.sh` hardcodes a machine-specific `VLLM_VENV` directory or sets `MODEL` to a model other than stock `Qwen3-8B`. | **falsified** (`start_llm.sh` hardcodes a local `VLLM_VENV` path that exits `1` when missing and sets `MODEL="huihui-ai/Huihui-Qwen3-VL-8B-Instruct-abliterated"`). |
| Copying `.env.example` to `.env` configures `ACE_STEP_URL` and `LLM_URL` for `server.py`. | `.env.example` omits `ACE_STEP_URL` or `server.py` fails to read `.env`. | **falsified** (`.env.example` omits `ACE_STEP_URL`; `server.py` reads `ACE_STEP_URL` and `LLM_URL` only via `os.environ.get`, while `index.html` fetches `.env` over HTTP only for `GOOGLE_API_KEY`). |
| The repository root contains a standalone MIT `LICENSE` file matching `## License`. | No `LICENSE` or `LICENSE.md` file exists in the repository root tree. | **falsified** (no license file is present in the root tree). |
| `server.py` proxies `GET`/`POST` on `/ace-api/*` and `/llm-api/*`, and `index.html` wires all 6 ACE-Step task types (`text2music`, `cover`, `repaint`, `lego`, `extract`, `complete`) and 10 `/ace-api/v1/lora/*` endpoints (`list`, `load`, `unload`, `toggle`, `scale`, `status`, `preprocess`, `train`, `train/status`, `train/stop`). | Any listed proxy route, `data-task` button value, or `/ace-api/v1/lora/*` call is absent from `server.py` or `index.html`. | **not yet falsified** (present in committed source; compatibility with live external ACE-Step/vLLM servers remains untested here). |
| `synth.js` defines 14 scales, 12 root notes, 8 genre presets, 4 bridge types, and a `Filter → Distortion → Compressor → Limiter → Gain` master chain; `visualizer.js` creates 5 orbiting toroids, 3000 particles, and 4 color palettes. | Any listed count or Tone.js chain stage disagrees with `synth.js` or `visualizer.js`. | **not yet falsified** (present in committed source; live browser Web Audio and WebGL behavior remains untested here). |
| End-to-end execution with ACE-Step 1.5, the tag LLM, LoRA training, and Gemini textures succeeds within the documented VRAM tiers and leaves base-model weights unchanged after LoRA unload. | Any end-to-end run fails against current upstream APIs, exceeds the listed VRAM tier, or shows non-zero weight/output drift after LoRA unload. | **untested** (no execution harness, GPU telemetry log, or adapter-unload equivalence check is committed in this repository). |

## What We Cannot Falsify

- **Creative, musical, and visual design choices:** Default psychedelic shader palettes, kaleidoscope post-processing, the 8 genre preset parameter mappings (`synth.js`), 4 Gemini texture presets (`index.html`), fallback tag vocabulary, and sequencer layout are aesthetic and UX choices rather than empirical claims.
- **Repository architecture and boundary choices:** Using a zero-build static frontend with CDN-hosted Tone.js/Three.js, a stdlib-only Python proxy (`server.py`), browser IndexedDB storage, and external ACE-Step/vLLM/Gemini services is an engineering scope choice, not a falsifiable hypothesis.
- **Licensing intent and open-questions footer:** Stating `MIT` intent in this README (pending a committed root `LICENSE` file) and linking open prior-art questions in the footer are normative human governance and publication choices with zero weight inside formal or empirical verdicts.

## Features

### Sequencer & Sound Engine
- **8-Instrument Step Sequencer** — 16-step grid at 16th-note resolution with kick, bass, hi-hat, clap, acid, lead, perc, and stab tracks
- **Multi-Bar Patterns** — 1-4 bar loops with per-bar editing and tab navigation
- **Multi-Hit Steps** — Cycle through 1/2/3 hits per step for ratchets and drum rolls
- **Per-Instrument States** — Normal, force (bypasses intensity gating to trigger playback), and mute modes per track
- **Pattern Styles** — Multiple algorithmic styles per instrument (kick: 3 styles, bass: 5, hat: 4, clap: 4, lead: 4, perc: 4, stab: 4)
- **Musical Scales** — 14 scales (Major, Minor, Dorian, Phrygian, Lydian, Mixolydian, Harmonic Minor, Hungarian Minor, Locrian, Pentatonic Maj/Min, Blues, Whole Tone, Chromatic) and all 12 root notes
- **8 Genre Presets** — House, Techno, Psytrance, D&B, Hip-Hop, Ambient, Rock, Pop — each configures BPM range, scale preferences, and per-instrument style pools
- **Randomize** — One-click full pattern regeneration with new key, scale, and styles
- **Genre Randomize** — Click a genre preset to generate patterns using that preset's configured BPM range, scale pool, and instrument styles
- **WAV Export** — Record the current loop/arrangement and download as 16-bit PCM WAV

### Sound Design
- **Master Controls** — Intensity, filter cutoff (60Hz-20kHz), swing, distortion
- **Synth Parameters** — Bass decay, acid resonance, acid LFO rate, reverb mix, delay mix, kick punch
- **Audio Chain** — Filter → Distortion → Compressor → Limiter → Gain
- **Per-Instrument Synthesis** — MembraneSynth (kick), MonoSynth with portamento (bass), resonant square wave with LFO (acid), PolySynth with delay/reverb (lead), MetalSynth (hats), NoiseSynth (claps/perc)

### Song Arranger
- **Arrangement Sequencing** — Chain bars in any order for song-form playback
- **Loop vs Song Mode** — Toggle between sequential loop and custom arrangement
- **Bridge Generation** — 4 algorithmic transition types:
  - **Build-up** — Accelerating hats, rising perc, riser, kick dropout
  - **Breakdown** — Minimal acid + stabs only
  - **Fill** — Dense syncopated drum fill
  - **Drop** — Full energy with all instruments active
- **Block Management** — Add, copy, remove blocks; visual position tracking during playback

### AI Audio Generation (ACE-Step 1.5)
- **6 Task Types** — Text-to-music, cover, repaint, lego, extract, and complete modes
- **Text-to-Music** — Generate audio clips up to 240 seconds from text prompts
- **Cover** — Regenerate audio conditioned on a source file, controlling faithfulness via strength slider (0-1)
- **Repaint** — Inpaint a region of an audio file (specify start/end in seconds) while preserving the rest
- **Lego** — Remix specific tracks within an audio file (e.g. replace just the drums)
- **Extract** — Isolate a single track/stem from a mixed audio file
- **Complete** — Continue or extend an existing audio file
- **Source Audio** — Upload files, pick from the sample bank, or record the live sequencer loop
- **Reference Audio** — Optionally provide a style reference to influence any generation
- **One-Click Cover** — COVER button in sequencer records the current loop and opens prompt preview in cover mode
- **Prompt Preview** — Review and edit the full prompt before sending to ACE-Step; shows active task type and source info
- **Generation Controls** — Duration, inference steps (4-32 in steps of 4, e.g. 4/8/16/32), guidance scale, seed, LM temperature
- **Prompt Engineering** — Auto-generates structure tags ([Intro], [Build], [Drop], [Breakdown], [Outro]) based on duration
- **Key/Scale Sync** — Auto-passes current BPM, root note, and scale to the generation model as metadata
- **Seed Control** — Fixed seed for reproducible A/B testing, or random (-1)
- **Vocal Mode** — Toggle instrumental vs vocal with lyrics input
- **Auto-Download** — Generated clips are automatically added to the sample bank

### LLM Tag Cascade
- **Dynamic Tags** — 8 categories (subgenre, instruments, mood, characteristics, timbre, era, production, region) generated by a local LLM based on selected genres
- **12 Genre Seeds** — Techno, House, Trance, D&B, Hip Hop, Ambient, Pop, Rock, Jazz, Classical, Metal, World Music
- **Multi-Select Genres** — Select multiple genres; each adds to the prompt without clearing others
- **Custom Text** — Type additional text after auto-generated tags; preserved across tag clicks
- **Fallback Mode** — Hardcoded tags displayed if the LLM is offline

### Sample Management
- **Sample Bank** — Generated clips stored in IndexedDB with preview, edit, download, delete
- **4 Sample Slots** — Color-coded (orange/green/blue/magenta) looping players synced to transport
- **Sample Mixer** — Per-slot volume (-40 to +6 dB), mute, loop toggle, clear
- **Clip Editor** — Waveform display with start/end trim sliders, preview, save-as-new or replace
- **Sample Library** — Full gallery modal with rename, re-order, slot assignment, download

### Beat Maps
- **Save/Load** — Persist complete synth state (patterns, hits, instrument states, BPM, key, scale, arrangement) to IndexedDB
- **Map Browser** — List saved maps with timestamps, click to load, delete

### AI Textures (Google Gemini)
- **Texture Generation** — Create psychedelic textures via Google Gemini image API (`gemini-3-pro-image-preview` in `api.js`)
- **4 Presets** — Neon geometry, organic bioluminescent, fractal electric, cyberpunk circuitry
- **Application Modes** — Apply to 3D tunnel background or geometry surfaces (triplanar mapping)
- **Gallery** — Thumbnail grid of generated textures with click-to-apply, persistent in IndexedDB

### 3D Visualization
- **Reactive Geometry** — Central morphing icosahedron (solid + wireframe) with custom displacement shaders
- **Orbiting Toroids** — 5 ring shapes with dynamic audio-responsive scaling
- **Particle System** — 3000 particles with frequency-band color modulation
- **Tunnel Background** — Spherical tunnel with radial patterns and pulsing textures
- **Post-Processing** — UnrealBloom, kaleidoscope shader (initialized at 6 sides; dynamically 4-10 sides with intensity), chromatic aberration (spikes on kick)
- **4 Color Palettes** — Auto-cycling every 8 seconds with smooth interpolation
- **Camera Controls** — Mouse-drag orbit, right-drag dolly zoom, auto-sway oscillation

### LoRA Studio
- **Adapter Management** — Load, unload, toggle, and scale LoRA adapters for ACE-Step's DiT decoder
- **Adapter Browser** — Scan output directory for trained adapters, click to select
- **Training Pipeline** — Preprocess audio → train LoRA → use for generation (see [LoRA Training Guide](#lora-training-guide) below)
- **Training Controls** — Configurable rank, alpha, epochs, learning rate with real-time progress monitoring

---

## Quick Start

```bash
# Start the web server
python3 server.py 8080
```

Open `http://localhost:8080` in your browser. The sequencer and 3D visuals run without ACE-Step, vLLM, or Gemini backends (note: `index.html` loads Tone.js and Three.js from `cdn.jsdelivr.net`, so initial load requires CDN access).

### With AI Audio Generation

Run [ACE-Step 1.5](https://github.com/ace-step/ACE-Step) on port 8001:

```bash
cd /path/to/ACE-Step-1.5
uv run acestep-api --init-llm --lm-model-path acestep-5Hz-lm-4B
```

The proxy server forwards `/ace-api/*` automatically:

```bash
ACE_STEP_URL=http://localhost:8001 python3 server.py 8080
```

### With LLM Tag Generation

Serve a local LLM via vLLM on port 8002 for dynamic tag cascade:

```bash
bash start_llm.sh
```

As committed, `start_llm.sh` targets an 8B parameter model (`huihui-ai/Huihui-Qwen3-VL-8B-Instruct-abliterated`, estimated ~17-20 GB VRAM) and hardcodes a machine-specific local `VLLM_VENV` path that must be updated before running on another host. Without it, fallback hardcoded tags are shown.

---

## Configuration

Copy `.env.example` to `.env` and add your API keys:

```bash
cp .env.example .env
```

| Variable | Purpose | Default |
|----------|---------|---------|
| `GOOGLE_API_KEY` | Google Gemini API key for texture generation | — |
| `ACE_STEP_URL` | ACE-Step server URL | `http://localhost:8001` |
| `LLM_URL` | vLLM server URL for tag generation | `http://localhost:8002` |

> **Runtime note:** `.env.example` lists `GOOGLE_API_KEY` and `LLM_URL` (not `ACE_STEP_URL`). `server.py` reads `ACE_STEP_URL` and `LLM_URL` from process environment variables rather than parsing `.env`, binds all interfaces (`0.0.0.0`), and serves the working directory statically so `index.html` can fetch `.env` over HTTP to read `GOOGLE_API_KEY`. Run `server.py` only on trusted local networks.

---

## LoRA Training Guide

The LoRA Studio provides a browser interface for fine-tuning an external ACE-Step DiT decoder on your own audio to create custom sound adapters.

### How LoRA Works

LoRA (Low-Rank Adaptation) injects small trainable matrices into the model's attention layers (q/k/v/o projections) while keeping the base model frozen during training:

- **Small adapter files** (~5-20 MB estimated vs 6+ GB base model)
- **Adapter-only training** (estimated minutes to hours rather than full base-model retraining; unbenchmarked in this repo)
- **Frozen base weights during training** — load/unload adapters through ACE-Step's LoRA endpoints
- **Scalable influence** — scale slider from 0% to 200% (`0.0` to `2.0`; `1.0` = 100% effect)

### Preparing Your Dataset

**Supported formats:** `.wav`, `.mp3`, `.flac`, `.ogg`, `.opus`

**Directory structure — put audio files in a folder:**

```
my_dataset/
├── track1.wav
├── track2.mp3
├── ambient_pad.flac
├── bassline_loop.ogg
└── ...
```

**Optional enhancements:**

- **Companion lyrics:** Place a `.txt` file with the same name next to an audio file to provide lyrics
  ```
  my_dataset/
  ├── vocal_track.wav
  ├── vocal_track.txt    ← lyrics for vocal_track.wav
  ```
- **CSV metadata:** Place a CSV file in the directory with columns for `filename`, `bpm`, `keyscale`, `caption` to pre-fill metadata (avoids LLM auto-labeling for those fields)

**Recommended starting guidelines:**
- 5-50 audio files is a typical starting range for LoRA training
- Consistent style/genre across files helps keep adapter outputs coherent
- Files can be any length (up to 240 seconds; longer files are truncated)
- Stereo or mono both work (mono is auto-duplicated to stereo)
- 48kHz is native sample rate (others are resampled automatically)

### Step 1: Preprocessing

Click **PREPROCESS** in the LoRA Studio after entering your audio directory path. This runs three stages in the external ACE-Step backend:

**1a. Scan** — Walks the directory tree, discovers audio files, loads companion lyrics/CSV metadata, calculates durations.

**1b. Auto-Label** — For each audio file, the system:
1. Encodes the audio into semantic tokens via the DiT model's audio encoder
2. Sends tokens to the 5Hz LLM which generates:
   - **Caption** — Natural language description ("dark rolling psytrance bassline with squelchy 303 acid")
   - **Genre tags** — Style classifications
   - **BPM** — Estimated beats per minute
   - **Key/Scale** — Detected musical key
   - **Time signature** — 4/4, 3/4, etc.
   - **Language** — Vocal language (or "instrumental")
   - **Lyrics** — Transcribed lyrics (if vocal)

   CSV-provided metadata is preserved and not overwritten.

**1c. Tensor Conversion** — For each labeled sample:
1. Load audio at 48kHz stereo
2. Encode through VAE → `target_latents` (compressed audio representation)
3. Tokenize caption + metadata → `text_hidden_states` (text condition)
4. Tokenize lyrics → `lyric_hidden_states` (lyric condition)
5. Fuse conditions through the model encoder → `encoder_hidden_states`
6. Build context latents from silence template → `context_latents`
7. Save all tensors to a `.pt` file (~1-10 MB per sample, approximate)

The tensor directory path auto-fills after preprocessing completes.

**Why preprocess?** VAE and text encoding run once upfront so training loads pre-computed tensors directly without re-running the VAE or text encoder on each epoch.

### Step 2: Training

Set your parameters and click **START TRAINING**:

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| **Rank** | 1-64 | 8 | LoRA rank — higher = more capacity but more VRAM |
| **Alpha** | 1-128 | 16 | Scaling factor — `alpha/rank` controls LoRA strength |
| **Epochs** | 1-500 | 100 | Training iterations over the full dataset |
| **LR** | 1e-6 to 1e-2 | 1e-4 | Learning rate (log scale slider) |

**What happens during training:**

1. LoRA matrices are injected into the DiT decoder's attention layers (q_proj, k_proj, v_proj, o_proj)
2. All base model parameters are frozen — only LoRA matrices train
3. Each step:
   - Load pre-computed tensors (target audio latents + conditions)
   - Sample random noise and a discrete timestep from the turbo schedule
   - Interpolate between noise and audio: `x_t = t * noise + (1-t) * audio`
   - Forward through decoder to predict the flow (velocity from audio to noise)
   - Compute MSE loss between predicted and actual flow
   - Update only LoRA parameters via AdamW optimizer
4. Checkpoints saved every N epochs (default 10) with full PEFT adapter format

**Training tips:**
- Start with defaults (rank=8, alpha=16, lr=1e-4, 100 epochs)
- Watch the loss curve — it should decrease and plateau
- Higher rank (16-32) for complex style changes, lower (4-8) for subtle tweaks
- Reduce LR (1e-5) if loss is unstable, increase (5e-4) if learning is too slow
- Training locks the inference executor — generation is paused during training

**Output structure:**
```
lora_output/
└── lora_20250208_143022/
    ├── adapter/
    │   ├── adapter_config.json
    │   └── adapter_model.safetensors
    ├── lora_weights.pt
    └── checkpoints/
        ├── epoch_10/
        ├── epoch_20/
        └── ...
```

### Step 3: Using Your LoRA

1. Click **REFRESH** in the adapter browser to see your trained adapters
2. Click an adapter to fill the path field
3. Click **LOAD** — the status dot turns green
4. Click **ON** to activate — dot turns cyan
5. Adjust **SCALE** slider (0.0 = base model, 1.0 = full LoRA effect; UI range 0.0-2.0)
6. Generate audio as normal — your LoRA influences the output style

**Controls:**
- **ON/OFF** — Toggle LoRA without unloading (calls the backend's PEFT enable/disable toggle)
- **SCALE** — Blend between base model and LoRA (useful for subtle influence)
- **UNLOAD** — Request adapter unload in the ACE-Step backend (frees LoRA memory)

You can load different adapters for different generation tasks. Unloading sends a `/v1/lora/unload` request to the external ACE-Step/PEFT backend; bit-for-bit base-model weight preservation depends on that backend and is not verified by this repository.

---

## Architecture

```
Browser (localhost:8080)
├── index.html      — UI, sequencer grid, all controls, LoRA Studio
├── synth.js        — Tone.js audio engine, pattern generation, arrangement
├── visualizer.js   — Three.js 3D scene, shaders, post-processing
├── api.js          — Google Gemini texture API, IndexedDB for textures
└── samples.js      — ACE-Step client, audio conditioning, IndexedDB for samples

server.py (Python, port 8080)
├── Static file server
├── /ace-api/*  → ACE-Step proxy (port 8001)
└── /llm-api/*  → vLLM proxy (port 8002)

ACE-Step 1.5 (port 8001)
├── Music generation (DiT + VAE + 5Hz LM)
├── 6 task types (text2music, cover, repaint, lego, extract, complete)
├── LoRA training pipeline
└── 10 LoRA REST endpoints

vLLM (port 8002)
└── Tag LLM for tag generation (Qwen3-8B family; start_llm.sh sets Huihui-Qwen3-VL-8B-Instruct-abliterated)
```

## Tech Stack

- [Tone.js 14.7.77](https://tonejs.github.io/) — Web Audio synthesis
- [Three.js r160](https://threejs.org/) — 3D graphics (ES module)
- [ACE-Step 1.5](https://github.com/ace-step/ACE-Step) — AI music generation with LoRA support
- [Google Gemini](https://ai.google.dev/) — AI image generation for textures
- [vLLM](https://github.com/vllm-project/vllm) — LLM inference for dynamic tag generation
- [PEFT](https://github.com/huggingface/peft) — Parameter-Efficient Fine-Tuning for LoRA adapters

## VRAM Requirements

The figures below are approximate planning estimates and are not backed by committed GPU telemetry logs in this repository.

| Component | VRAM | Required? | Notes |
|-----------|------|-----------|-------|
| ACE-Step 1.5 (DiT + VAE + 5Hz LM) | ~27 GB | Yes (for AI audio) | Core music generation |
| Tag LLM (default: Qwen3-8B family via vLLM; `Huihui-Qwen3-VL-8B-Instruct-abliterated` in `start_llm.sh`) | ~17-20 GB | No | Fallback hardcoded tags work without it |
| LoRA Training | ~5-15 GB additional | No | Only during active training |
| **Full stack** | **~50-60 GB** | | All services + training |

### Configuration Tiers

| Setup | VRAM Needed | What Works |
|-------|-------------|------------|
| **Sequencer only** (no AI) | 0 GB | Step sequencer, sound engine, 3D visuals — no GPU needed |
| **ACE-Step only** | ~27 GB | AI audio generation + sequencer (no dynamic tags) |
| **ACE-Step + small LLM** | ~30-35 GB | Full features with a lighter tag model (see below) |
| **ACE-Step + 8B LLM** | ~45-50 GB | Full features with the default 8B tag model (tag quality unbenchmarked) |
| **Everything + LoRA training** | ~55-65 GB | All features including fine-tuning |

### Using a Smaller Tag LLM

The default 8B model is optional and its tag quality is not formally benchmarked against smaller models in this repository. You can swap it for a smaller model by editing `start_llm.sh`:

```bash
# 3B model (~6-8 GB VRAM) — lighter alternative
MODEL="Qwen/Qwen2.5-3B-Instruct"

# 1.5B model (~3-4 GB VRAM) — lower VRAM option
MODEL="Qwen/Qwen2.5-1.5B-Instruct"

# 0.5B model (~1-2 GB VRAM) — minimal VRAM option
MODEL="Qwen/Qwen2.5-0.5B-Instruct"
```

Or skip the tag LLM entirely — the app falls back to hardcoded genre tags when no LLM is available.

## License

MIT (declared in this README; no standalone `LICENSE` file is currently committed in the repository root).

---

*Open frontier questions & prior-art calls: [nulspec.com/questions](https://nulspec.com/questions/) · Minimal Viable Corpus v1.1 (`btih:6bb952396faccd6d30d9b3e5b76d51b30582cc0b`) — pointers to earlier work or concrete counterexamples are welcome.*
