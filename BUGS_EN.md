# H3 Omni / Maestro & Seedance 2.5 — Empirical Bug Playbook (EN)

Comprehensive catalog of empirically verified failure modes, quantization traps, and prompting fixes for consistent **30-second multi-shot AI video clips** (Maestro / H3 Omni / Qwen3-VL / Kugelaudio 360° / Seedance camera choreography).

*Deutsche Version: [`BUGS_DE.md`](./BUGS_DE.md) | Overview & Usage: [`README.md`](./README.md)*

---

## Table of Contents
1. [Prompt Structure, Token Budget & Reference Slots](#1-prompt-structure-token-budget--reference-slots) (`#002`, `#040`, `#044`, `#051`, `#057`, `#073`, `#078`)
2. [Audio, Dialogue Timing, Speech & Anti-Babble](#2-audio-dialogue-timing-speech--anti-babble) (`#042`, `#043`, `#046`–`#049`, `#052`–`#056`, `#059`, `#063`, `#067`, `#075`, `#084`)
3. [Anti-Loop Choreography, Camera & 30s Editing](#3-anti-loop-choreography-camera--30s-editing) (`#074`, `#076`, `#080`–`#083`, `#086`)
4. [Character Isolation, Anatomy & Anti-Clone Locks](#4-character-isolation-anatomy--anti-clone-locks) (`#058`, `#060`–`#062`, `#072`, `#079`, `#085`, `#088`)
5. [Architecture, Lighting, B&W Chroma Drift & Physics](#5-architecture-lighting-bw-chroma-drift--physics) (`#050`, `#064`–`#066`, `#068`–`#071`, `#077`, `#087`)

---

## 1. Prompt Structure, Token Budget & Reference Slots

### BUG #002 — Single-Line Window Integrity
* **Symptom:** Line breaks inside a clip prompt cause batch parsers or queue runners to drop audio or negative prompt blocks.
* **Rule & Fix:** Every 30s window must be formatted as **one continuous single line** (collapse all `\r`/`\n` into spaces).

### BUG #040 — Hard 7,000-Character Cap (Qwen3-VL Attention Collapse)
* **Symptom:** Exceeding ~7,000 characters collapses Qwen3-VL encoder attention: characters babble uncontrollably, building facades morph, and animals clone.
* **Rule & Fix:** Hard cap at **7,000 characters**; ideal sweet spot is **5,800 – 6,550 characters** (~1,450–1,650 tokens).

### BUG #044 — Style LoRA Trigger Placement
* **Symptom:** If the LoRA trigger is omitted from the positive prompt or accidentally leaked into `negative_prompt`, the entire film grade vanishes.
* **Rule & Fix:** Place the LoRA token (e.g., `ASTROCINEMAV01K2T`) inside `[Shot 1]` of the positive prompt—**never** in `negative_prompt`.

### BUG #051 — Negated Motion Triggers & Onomatopoeia Text Leaks
* **Symptom:** Diffusion models frequently ignore negation prefixes (`without orbiting`, `never panning`, `zero mouth movement`) and actively render the noun/verb (`orbiting`, `panning`). Written sound effects (`KLANG-KRRRACK`) are painted verbatim as floating letters in the frame.
* **Rule & Fix:** Replace negated prohibitions with positive physical states (`locked-off fixed camera`, `straight linear path`), and keep all sound-effect text in the audio/soundscape block only.

### BUG #057 — Full-Bleed 16:9 Frame Lock (Anti-Pillarbox)
* **Symptom:** At LoRA weights of `0.70–0.80`, frames frequently shrink inward or develop fake black borders.
* **Rule & Fix:** Explicitly lock the opening line: `full-bleed edge-to-edge 16:9 widescreen frame filling the entire canvas with zero borders`.

### BUG #073 — Contiguous 1–9 Picture Slot Indexing (`picture 1` – `picture 9`)
* **Symptom:** Slot numbers > `picture 9` or skipped indices (`picture 1`, `picture 3` without `picture 2`) cause identity swapping across subjects.
* **Rule & Fix:** Map only the active visual references for that specific clip contiguously from `picture 1` up to a maximum of `picture 9`.

### BUG #078 — Equipment Leaks & "Statue" Freeze Triggers
* **Symptom:** Words like `tripod`, `boom-mic`, `camera rig`, or bare `microphone` cause actual camera rigs and mic booms to appear in frame. Phrases like `stands completely still` or `body frozen` freeze humans into rigid mannequins.
* **Rule & Fix:** Use `locked-off fixed camera mount` and `spherical room acoustics` instead of gear words (allow `silver ribbon microphone` only when explicitly describing an on-stage musical prop). Always include natural micro-motion (`steady breathing, subtle weight shift`).

---

## 2. Audio, Dialogue Timing, Speech & Anti-Babble

### BUG #042 — Explicit Timestamped Dialogue Syntax
* **Symptom:** Without strict millisecond spans, H3 Omni scatters speech arbitrarily across the 30s timeline.
* **Rule & Fix:** Always bind speaker, voice ID, slot, and exact timestamps:  
  `From 00:08.200 to 00:11.600, [SPEAKER // VOICE: Voice_ID] Speaker (picture X) says (tone): "Line"`

### BUG #043 — Positive-Prompt Artifact & Babble Poison Words
* **Symptom:** Tokens such as `babble`, `gibberish`, `phantom chatter`, `talking puppet`, `fragile`, `unreal engine`, `cgi`, or `3d render` in positive text actively induce audio gibberish or plastic visuals. Mentioning `dog`/`canine` without a dog in the cast spawns stray dogs.
* **Rule & Fix:** Strip all poison/engine tokens from the positive body.

### BUG #046 — Spell Out All Digits in Spoken Dialogue
* **Symptom:** Raw digits like `"Pier 7"` or `"1947"` inside dialogue quotes confuse pronunciation or switch the TTS language briefly to English.
* **Rule & Fix:** Write every number out as full spoken words (`"Pier seven"`, `"nineteen forty-seven"`).

### BUG #047 — Single Non-Competing Audio Header
* **Symptom:** Combining `Audio Delivery:` and `LIP-SYNC LOCK:` in the same window creates conflicting audio control anchors.
* **Rule & Fix:** Use one clean audio track section (`spoken_dialogue:`) per speaking window.

### BUG #048 — Window Boundary Silence Buffers & Speaker Cap
* **Symptom:** Having `>= 3` dialogue turns or speaking up to `00:30.000` causes sliding-window bleed and babbling at clip boundaries.
* **Rule & Fix:**
  * Maximum **1 dialogue line** per 30s window (at most 2 separated by `>= 2.0–4.0s` of explicit silence).
  * Window 2+: Enforce **`>= 1.8s–2.0s` silent lead-in** before speech begins.
  * Enforce **`>= 1.5s` silent end buffer** before `00:30.000`.

### BUG #049 — Words-Per-Second Budget (`1.90 – 2.45 words/sec`)
* **Symptom:** Giving too many seconds for a short line invites filler gibberish; giving too few seconds truncates the final word.
* **Rule & Fix:** Time every line strictly to **`~2.0–2.45 words/sec`** (e.g., 7 words across `3.2–3.5s`).

### BUG #052 — Unstable Vocal Delivery Modifiers
* **Symptom:** Modifiers such as `whisper`, `whispering`, `trembling voice`, or `mumbled` degrade non-English vocal synthesis into stutters and hissing.
* **Rule & Fix:** Use steady, clear delivery tags (`low, grave, controlled`, `firm, urgent`).

### BUG #053 — Clean Dialogue Punctuation
* **Symptom:** Compound punctuation (`?!`, `!?`) or ellipses (`...`, `…`) break TTS prosody.
* **Rule & Fix:** Use standard single punctuation only (`.`, `,`, `!`, `?`).

### BUG #054 — Silent Background Crowds
* **Symptom:** Prompts describing `panicked bystanders`, `crowd screams`, or `onlookers scatter` generate unwanted phantom background shouts (*"Hey!"*, *"Oh my god!"*).
* **Rule & Fix:** Describe background pedestrians explicitly as quiet (`silent dark silhouettes walking past`).

### BUG #055 — Unobstructed Mouth Visibility During Speech
* **Symptom:** `over-the-shoulder` or `rear-side` angles hide the speaker's lips, causing voice swapping between characters or garbled audio.
* **Rule & Fix:** Shoot all spoken lines in a `locked front 3/4 close-up with unobstructed mouth clearly visible`.

### BUG #056 — Synchronous Lip Locks Inside Visual Shots
* **Symptom:** Putting silence cues only in `spoken_dialogue:` still allows muted on-camera faces to move their lips.
* **Rule & Fix:** Enforce `firmly closed unmoving lips` inside **every silent human shot description** in addition to the `spoken_dialogue:` block.

### BUG #059 — Native Language Lock Without Accent Poison Words in Negative Prompt
* **Symptom:** Words like `British`, `English`, `American`, or `foreign accent` **even inside `negative_prompt`** act as positive audio triggers in H3 Omni, injecting an unwanted foreign accent!
* **Rule & Fix:** Never place language/accent names in `negative_prompt`. Anchor the target language purely positively (`pure native standard German (native German speaker), natural on-set spherical room acoustics`).

### BUG #063 — Organic On-Set Spherical Acoustics
* **Symptom:** Terms like `synthetic TTS`, `studio voiceover`, `ducking ambient audio`, or `dry isolated vocal` produce flat voiceover-like speech.
* **Rule & Fix:** Always anchor `natural on-set spherical room acoustics / Kugelaudio 360°`.

### BUG #067 — Hard Anti-Babble & Silent-Window Purity
* **Symptom:** Including `speaking`, `talking`, `voices`, `murmur`, `breathing`, `sigh`, `humming`, or `radio static` anywhere (even in `negative_prompt`) triggers unwanted vocalizations. Leaving an empty `spoken_dialogue:` header on an instrumental clip forces a phantom voice track.
* **Rule & Fix:** Omit `spoken_dialogue:` completely on instrumental windows. Avoid breath/voice trigger words (permit `singing` only during explicit stage/club vocal performances with a ribbon mic). Avoid mid-line period splits inside dialogue quotes—join clauses with a comma so pauses don't invite gibberish.

### BUG #075 — Post-Dialogue Face Cutaway (Stopping Repeated Lines)
* **Symptom:** Lingering on the speaker's face for >5–10 seconds after they finish speaking causes the model to **repeat the same line twice**.
* **Rule & Fix:** Immediately lock the jaw (`jaw locked at 00:XX.XXX`) and hard-cut in the very next shot off the face onto an **85mm object/hand macro** or another physical action.

### BUG #084 — Text-Encoder Quantization Phoneme Loss (`NVFP4` vs. `Quanto INT8`)
* **Symptom:** Speech slurs or drops difficult consonant clusters (e.g., German `"fälst"` instead of `"fälscht"`) despite clean timing and wording.
* **Root Cause:** 4-bit text-encoder quantization (`NVFP4 AWQ`) loses tokenizer embedding precision on dense consonant/umlaut clusters. **Increasing sampling steps will NOT fix this**, because steps only refine image denoising, not text encoding.
* **Rule & Fix:**
  1. Switch the text encoder to **8-bit (`Quanto INT8`)** (safe `~2 GB` VRAM overhead vs. `BF16` OOM crash risk on 16 GB GPUs).
  2. Keep sampling steps at `30`.
  3. Swap notorious tongue-twister clusters for smoother synonyms when scripting.

---

## 3. Anti-Loop Choreography, Camera & 30s Editing

### BUG #074 — Linear Axis Paths Instead of Spirals or Rhythmic Cycles
* **Symptom:** Phrases like `spiral tracking glide`, `upward spiral camera flight`, `rhythmic drips`, or `hypnotic pulse` produce morphing spiral staircases and time loops.
* **Rule & Fix:** Stick strictly to straight linear A➔B axis trajectories.

### BUG #076 — Active Page-Turning on Books & Printed Matter
* **Symptom:** Static open books, journals, or dossiers cause diffusion models to freeze or rock back and forth in a loop.
* **Rule & Fix:** Whenever printed matter appears, explicitly animate fingers flipping pages (`natural fingers turning damp pages one by one`) to force irreversible forward time.

### BUG #080 — Minimum Shot Duration `>= 2.0s`
* **Symptom:** Cuts shorter than `2.0s` destabilize 30s trajectory planning and distort motion.
* **Rule & Fix:** Keep every shot at `>= 2.0s` (sweet spot: 6–7 dynamic shots of `3.2s–5.2s` each per 30s window).

### BUG #081 — Steady Constant Lighting Instead of Flicker/Strobe
* **Symptom:** Cyclic lighting descriptors (`flicker`, `flickering`, `pulsing`, `strobe`) directly trigger cyclic visual motion loops.
* **Rule & Fix:** Always use steady constant light sources (`steady directional lamp`, `steady tactical beam sweeping from A to B`).

### BUG #082 — Strict Unidirectional A➔B Camera Vectors (Berati Choreography)
* **Symptom:** Open-ended terms like `cinematic camera movement`, `camera explores the room`, or `360 orbit` induce pendulum back-and-forth bounces and spinning in place.
* **Rule & Fix:** Lock a mathematical vector + explicit anti-bounce constraints on every shot:
  * Dialogue: `locked 3/4 profile, zero pan/orbit`
  * Z-Axis Motion: `linear A-to-B forward dolly on locked Z-axis, zero reverse bounce, locked level horizon`
  * Lateral Motion: `lateral left-to-right parallel tracking at fixed height, zero bounce`
  * Pans: `single unidirectional snap pan locking on target` (prefer `snap pan` over `whip-pan`)
  * Arcs: Hard-cap angle (`strictly limited 45-degree arc, zero 360 orbit`).

### BUG #083 — Irreversible A➔B Physical State Transitions
* **Symptom:** Passive atmospheric filler (`fog swirls aimlessly`, `looks around`, `waits passively`) invites temporal loops.
* **Rule & Fix:** Every 3–5 second beat must execute a **physically irreversible A➔B state change** (latch bolt snaps broken, glass shatters down, ledger slaps shut, lever wrenches open), interleaved with **85mm detail macros**.

### BUG #086 — Head-to-Tail Vector Continuity Across Multi-Clip Merges
* **Symptom:** Merging multiple 30s clips feels disjointed when Clip `N` ends on a ground-level floor skim and Clip `N+1` abruptly resets to a 90° rooftop drone plunge.
* **Rule & Fix:**
  * **Vector Preservation:** If Clip `N` ends moving forward on a Z-axis through a doorway, open Clip `N+1` on the same forward velocity inside the next room.
  * **Macro-to-Macro Match Cuts:** End Clip `N` on an 85mm prop detail (hand turning brass knob / snapping briefcase shut) ➔ open Clip `N+1` on a matching physical action (door swinging open / car door slamming).
  * **Reserve Drone Shots:** Use 90° top-down aerial drops strictly at Act/Scene boundaries when changing geographic locations.

---

## 4. Character Isolation, Anatomy & Anti-Clone Locks

### BUG #058 — Similar-Subject Clone Overload (`<= 2` Similar Male Refs)
* **Symptom:** Activating 3 or more visually similar male character references in one window causes beards, bald heads, or glasses to clone across every man on screen.
* **Rule & Fix:** Restrict simultaneous similar-looking male character references to `<= 2` per 30s clip.

### BUG #060 — Positive-Only Glasses Isolation
* **Symptom:** Putting `eyeglasses`, `glasses`, or `spectacles` in `negative_prompt` when another cast member wears glasses paradoxically leaks glasses onto bare-eyed characters!
* **Rule & Fix:** Keep all glasses tokens **out** of `negative_prompt`. Lock bare-eyed characters strictly in positive text: `bare unobstructed natural eyes with zero eyeglasses`.

### BUG #061 — Mutual Wardrobe Isolation Without Negative Leakage
* **Symptom:** Naming someone else's garment (`tactical vest`, `hoodie`) in `negative_prompt` causes the model to generate that exact garment.
* **Rule & Fix:** Define each character's wardrobe concisely in positive text (`solid dark charcoal-black plain smooth flat-front trenchcoat`) with zero cross-garment negative tokens.

### BUG #062 — Two-Arms Anatomy Lock (Anti-Third-Arm)
* **Symptom:** During grabbing, holding, or aiming actions, diffusion models frequently sprout a third arm from the torso/coat edge.
* **Rule & Fix:** Always specify `two hands only` / `strictly two human arms` in positive text paired with `extra limbs, extra arm, third arm, three arms` in `negative_prompt`.

### BUG #072 — Single-Animal Anti-Clone Lock
* **Symptom:** Active animal references (dogs, horses) easily duplicate into twin animals in wide or tracking shots.
* **Rule & Fix:** Enforce `one single lone [Animal] (strictly one [animal] only)` positively and `duplicate [animal], second [animal], two [animals], cloned [animal]` in `negative_prompt`.

### BUG #079 — Frame-Crop Anatomy Consistency
* **Symptom:** Mentioning `boots`, `feet`, `shoes`, or `knees` inside a face or chest close-up pulls the camera abruptly into a wide shot or hallucinates lower-body limbs mid-torso.
* **Rule & Fix:** In `3/4 close-up`, `face close-up`, and `chest-up` shots, mention **only** upper-body elements (jaw, collar, shoulders, eyes).

### BUG #085 — Absent-Character Leakage in Warning Scenes
* **Symptom:** A character warns others (*"Stay away from [Antagonist]!"*), while cast priors cause `[Antagonist]` to appear standing a few feet away in the background.
* **Rule & Fix:** In warning or ambush-prep scenes, avoid naming the absent person in the visual shot prompt or explicitly lock an empty stage (`empty rain alley, zero presence of [Antagonist]`), framing spoken warnings around ledgers, plots, or places instead.

### BUG #088 — Finger & Hand Anatomy Under Fine Manipulation (Hook-Hand Fix)
* **Symptom:** Asking for delicate fingertip fiddling on tiny mechanisms (turntable tonearms/needles, small latches) yields deformed claw or hook hands.
* **Rule & Fix:** Never prompt delicate fingertip manipulation on tiny hardware. Show delicate rotating machinery (e.g., spinning 78rpm turntables) in **hand-free 85mm macros**; keep manual interactions as solid whole-hand/palm grips (`natural five-fingered hands, firm whole-hand grip`) with `hook hand, claw hand, deformed fingers` in `negative_prompt`.

---

## 5. Architecture, Lighting, B&W Chroma Drift & Physics

### BUG #050 — Painted Vehicle Text Artifacts
* **Symptom:** Specific model names or striping keywords (`sprinter`, `martinshorn`, `orange stripe`) get rendered as garbled fake text plastered onto vehicles.
* **Rule & Fix:** Use era-accurate clean physical shapes (`dark 1940s patrol sedan`, `unmarked coupe`).

### BUG #064 / #065 / #066 / #068 — Articulated Vehicle, Rail & Undercarriage Physics
* **Symptoms:** Trains/convoys spawn infinite phantom wagons (`#064`), wheels drift off tracks onto gravel (`#065`), trailers roll detached without a tractor/locomotive (`#066`), or undercarriage wheels ignite when `embers`/`sparks` appear (`#068`).
* **Rule & Fix:** State exact unit count, lock surface contact (`flanged wheels squarely on top of twin steel railheads`), explicitly bind couplings (`coupled buffer-to-buffer with iron drawbars`), and enforce `clean unlit undercarriage` away from sparks.

### BUG #069 — Exterior Motion Crispness & Step Count
* **Symptom:** Fast exterior scenes (driving rain, running, horses, traffic) smear into mush at low sampling steps or vague motion cues.
* **Rule & Fix:** Use at least `30` sampling steps (`50` for intense rapid exterior chase sequences) and anchor motion cleanly against solid ground props (curb puddles, brick pillars, planks).

### BUG #070 — 4-Point Spatial Anchoring Without Location Refs
* **Symptom:** Without a location reference image, interior room geometry reshuffles randomly between cuts.
* **Rule & Fix:** Explicitly anchor foreground, left boundary, right boundary, and rear exit in every shot (`fixed immovable architectural geometry`).

### BUG #071 — Rectilinear Optics Against Facade Morphing
* **Symptom:** Wide distortion keywords (`wide field distortion`, `barrel distortion`, `fisheye`) bend building verticals—triggering both morphing facades and spinning spatial loops.
* **Rule & Fix:** Always specify `35mm rectilinear cinema prime, straight unwarped verticals` alongside `warping walls, shifting background architecture` in `negative_prompt`.

### BUG #077 — Anti-Ghosting & Solid Body Lighting at Doorways
* **Symptom:** Silhouetted or backlit characters stepping through misty doorways—or bright lanterns moving in fog—produce translucent "ghost-like" figures and double-exposure trails.
* **Rule & Fix:** Avoid heavy doorway backlighting; illuminate entering bodies directly with crisp key light and explicit floor shadows (`solid opaque body lit cleanly, casting crisp dark floor shadows, zero mist translucency, zero ghosting`), plus `ghosting, double exposure, afterimage, translucent trail, phantom figure` in `negative_prompt`.

### BUG #087 — Monochrome-to-Color Chroma Drift in 30s B&W Clips
* **Symptom:** A pure black-and-white clip abruptly flips into warm tint or full color 10–15 seconds in.
* **Root Causes:**
  1. Warm color/material nouns (`amber lamp`, `gold watch`, `brass saxophone`, `whiskey`) act as strong RGB triggers in the text encoder.
  2. A higher-weighted color/cinematic LoRA (`0.80`) overrides the B&W print LoRA (`0.75`).
  3. Over 30s (~750–900 frames), temporal VAE noise drifts naturally back toward RGB.
* **Rule & Fix:**
  * For **strict B&W**: Swap warm material words for chroma-neutral equivalents (`silver lamp`, `tarnished dark steel`, `polished chrome`, `clear glass`) and keep the B&W LoRA weight `>=` any secondary detail/cinematic LoRA.
  * **Artistic use**: Deliberately allow or trigger chroma shift at emotional/psychological turning points (cold B&W reality vs. warm illusion/seduction).
