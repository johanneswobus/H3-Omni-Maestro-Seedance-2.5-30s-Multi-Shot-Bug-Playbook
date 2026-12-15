# H3 Omni / Maestro & Seedance 2.5 — 30s Multi-Shot Bug Playbook

[![Language: EN](https://img.shields.io/badge/Docs-English-blue)](#files)
[![Sprache: DE](https://img.shields.io/badge/Doku-Deutsch-black)](#files)
[![Tested Clip Length](https://img.shields.io/badge/Clips-30s%20Multi--Shot-green)](#tested-baseline)

An empirical production guide and bug catalog for generating **long-form, coherent 30-second multi-shot video clips** with native lip-synced audio, stable architecture, consistent multi-character references, and **zero temporal loops**.

Every rule in this playbook was discovered and verified through iterative real-world rendering tests across **Maestro / H3 Omni (Qwen3-VL-32B text encoder + Kugelaudio 360°)** and **Seedance 2.5** camera choreography principles.

---

## Files

| File | Language | Description |
| :--- | :--- | :--- |
| [`BUGS_EN.md`](./BUGS_EN.md) | English | Full empirical bug catalog (`BUG #002` – `BUG #088`): symptoms, root causes, and copy-paste fixes |
| [`BUGS_DE.md`](./BUGS_DE.md) | Deutsch | Vollständiger Bug-Katalog (`BUG #002` – `BUG #088`): Symptome, Ursachen & direkte Prompt-/Setup-Lösungen |

---

## Why This Exists

Generating 30-second multi-shot clips pushes video-diffusion models to their limits. Without strict structural constraints, long 30s generations frequently suffer from:
* **Temporal motion loops** (back-and-forth oscillations, endless staircase climbing, idle swaying)
* **Ghost speech & babbling** (models hallucinating extra dialogue during silent tails or misinterpreting words like `whisper` or `voices`)
* **Negative prompt inversion** (putting `eyeglasses` or `British accent` in the negative prompt leaks glasses or British accents onto every character)
* **Text-encoder phoneme drops** (4-bit encoders slurring consonant clusters in non-English languages)
* **Identity & prop cloning** (glasses jumping between characters, extra arms, duplicate animals, morphing building facades)
* **Chroma drift in B&W** (30s monochrome clips suddenly flipping to color mid-clip)

This playbook documents **every observed failure mode** and the exact **positive-first prompt patterns** and **hardware/quantizer settings** that eliminate them.

---

## Tested Baseline & Recommended Settings

These rules were validated under the following baseline for 30-second 16:9 multi-shot clips:

| Parameter | Recommended Setting | Why |
| :--- | :--- | :--- |
| **Clip Duration** | `30s` (`00:00.000–00:30.000`) | Divided into **6–7 distinct shots** (`2.5s–5.5s` each, minimum `2.0s` per shot) |
| **Sampling Steps** | `30` (or `50` for fast outdoor action) | Keeps fine grain, raindrops, glass shards, and finger anatomy crisp without softening |
| **Text Encoder** | **`Quanto INT8`** *(Avoid `NVFP4 AWQ` for non-English dialogue)* | 4-bit quantizers corrupt rare consonant clusters and cause speech slurring (`BUG #084`); increasing sampling steps will **not** fix quantized phoneme loss |
| **Prompt Length** | **`5,800 – 6,550` characters** *(Hard cap `<= 7,000`)* | Above `~7,000` chars, Qwen3-VL attention collapses into babbling, morphing facades, and cloned animals (`BUG #040`) |
| **Formatting** | **Single line per window** | No line breaks inside a window prompt (`BUG #002`) |
| **Reference Slots** | **`picture 1` – `picture 9` max**, contiguous | Zero numbering gaps (`BUG #073`); max `<= 2` similar-looking male human refs per clip (`BUG #058`) |
| **LoRA Balance** | Monochrome/Style LoRA `>=` Secondary Detail LoRA | Prevents color LoRAs from overpowering B&W grading halfway through a 30s clip (`BUG #087`) |

---

## How to Use This Playbook

### 1. As a System Prompt / Linter for AI Story & Prompt Generators
When generating screenplays or shot-by-shot prompts with an LLM (Claude, Gemini, ChatGPT, or local Qwen/Llama):
1. Attach **`BUGS_EN.md`** (for English workflows) or **`BUGS_DE.md`** (for German workflows) to your context.
2. Instruct the model:
   > *"Generate all 30s multi-shot prompts strictly compliant with every rule in the attached Bug Playbook. Keep each window single-line, <= 6,550 chars, 6–7 shots with >= 2.0s per shot, irreversible A-to-B physical state changes, strict unidirectional camera vectors, and zero poison tokens in positive or negative prompts."*

### 2. Core Prompt Structure (30s Window Anatomy)
Keep each 30s window organized into these deterministic blocks on a single line:

```text
WINDOW N (00:00.000–00:30.000): REQUIRED_REFERENCE_IMAGES (K): picture 1 = ... | ... integrated_multimodal_description: [Shot 1] <LORA_TRIGGER> 100% full-bleed 16:9 frame, zero borders, 35mm rectilinear optics, straight unwarped verticals. Cast Setup: ... [Shot 1] (00:00.000–00:04.000) ... Camera: Linear A-to-B forward dolly on locked Z-axis, zero reverse bounce. Lighting: Steady tungsten practical. Motion: ... [Shot 2] ... [Lock: fixed immovable geometry, straight unwarped verticals, natural five-fingered hands zero hook hands, solid opaque bodies casting grounded floor shadows zero ghosting, linear A-to-B motion.] [Sync: Spoken once with crisp lip sync then jaw locked shut through cutaways, zero repeats.] spoken_dialogue: [Kugelaudio 360°] Language: ... complete vocal silence from 00:00.000 to ... with firmly closed unmoving lips. From ... to ..., [SPEAKER // VOICE: ID] Speaker (picture X) says (...): "..." Complete vocal silence from ... to 00:30.000 with firmly closed unmoving lips. overall_soundscape: ... non_diegetic_music: ... character_references: picture 1: ... negative_prompt: ...
```

### 3. The 6-Point Anti-Loop Checklist (Before Every Render)
1. **Unidirectional A➔B Camera Axis:** Never write *"cinematic camera movement"*, *"camera explores"*, or *"360 orbit"*. Always lock an explicit axis (`linear A-to-B forward dolly`, `lateral left-to-right track`, `single unidirectional snap pan locking on impact`).
2. **Irreversible State Transitions:** Replace passive beats (*"mist swirls"*, *"looks around"*) with irreversible physics (padlock snaps broken, door kicks open, glass shatters down, bolt locks shut).
3. **Cut Away After Dialogue:** Speak once cleanly inside a locked `3/4` close-up (`1.90–2.45 words/sec`), lock the jaw, and cut immediately in the very next shot to an off-face **85mm object macro** (hands/prop) so the model cannot loop back to speaking.
4. **4-Point Spatial Lock & Rectilinear Lens:** Anchor foreground, left boundary, right boundary, and exit vanishing point; always force `35mm rectilinear` / `straight unwarped verticals`.
5. **Steady Light Only:** Ban `flicker`, `pulsing`, and `strobe` from positive prompts — cyclic lighting triggers cyclic motion loops. Move steady light beams cleanly from A to B.
6. **Head-to-Tail Cut Matching:** Match the closing motion vector or 85mm macro of Clip `N` with the opening vector/macro of Clip `N+1` so merged clips feel like one continuous film rather than isolated episodes.

---

## Contributing

Pull requests adding newly verified edge cases, quantizer benchmarks, or model-specific prompt fixes are welcome. Please format new entries using the existing structure (`Symptom`, `Root Cause`, `Rule & Fix`, `Bad vs. Good Example`).
