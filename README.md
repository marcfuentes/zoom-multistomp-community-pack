# Zoom MultiStomp — Community Effect Pack (Wave 1 & Wave 2)

[![Download Wave 2](https://img.shields.io/badge/Download-Wave%202%20v2.0.0%20(ZIP)-2563eb?style=for-the-badge&logo=github)](https://github.com/marcfuentes/zoom-multistomp-community-pack/releases/download/v2.0.0/Zoom-MultiStomp-Community-Pack-Wave2-v2.0.zip)
[![Download Wave 1](https://img.shields.io/badge/Download-Wave%201%20v1.0.0%20(ZIP)-1e40af?style=for-the-badge&logo=github)](https://github.com/marcfuentes/zoom-multistomp-community-pack/releases/download/v1.0.0/Zoom-MultiStomp-Community-Pack-8FX-v1.0.zip)
[![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-ff5e5b?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/marcfuentes)
[![Instagram](https://img.shields.io/badge/Instagram-@no__identifier__music-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/no_identifier_music/)

> 🎧 **Video Demos:** Watch and hear these effects in action on [Instagram (@no_identifier_music)](https://www.instagram.com/no_identifier_music/).  
> ☕ **Support:** Both packs are 100% free! If you enjoy these algorithms and want to support ongoing DSP development, consider [buying me a coffee on Ko-fi](https://ko-fi.com/marcfuentes).

## Wave 2 Manuals (PDF)
- [Wave 2 Manual — English (PDF)](https://github.com/marcfuentes/zoom-multistomp-community-pack/blob/main/wave2/manuals/Manual_Wave2_EN.pdf)
- [Wave 2 Manual — Español (PDF)](https://github.com/marcfuentes/zoom-multistomp-community-pack/blob/main/wave2/manuals/Manual_Wave2_ES.pdf)

## Wave 1 Manuals (PDF)
- [Wave 1 Manual — English (PDF)](https://github.com/marcfuentes/zoom-multistomp-community-pack/blob/main/manuals/Manual_EN.pdf)
- [Wave 1 Manual — Español (PDF)](https://github.com/marcfuentes/zoom-multistomp-community-pack/blob/main/manuals/Manual_ES.pdf)

---

### Official User Manual & Parameter Reference Guide
**Compatible Hardware:** Zoom MS-70CDR & MS-50G (Firmware v2.10)  
**Pedal Category:** All effects are located under the **DELAY** category  
**Community Release:** Dedicated to Reddit `r/zoommultistomp` & Facebook MultiStomp Groups  

---

## Table of Contents
1. [Installation & Quick Start Guide](#1-installation--quick-start-guide)
2. [Quick Reference Matrix / Knob Cheat Sheet](#2-quick-reference-matrix--knob-cheat-sheet)
3. [Deep Dive Effect Manuals](#3-deep-dive-effect-manuals)
   - [1. LostFnd — Dual-Channel Ambient Multi-Effect](#1-lostfnd--dual-channel-ambient-multi-effect)
   - [2. Tunnel — Cyclic Drone & Reactive Ambient Loop](#2-tunnel--cyclic-drone--reactive-ambient-loop)
   - [3. SoftFoc — 90s Shoegaze Delayed Reverb & Symphonic Wash](#3-softfoc--90s-shoegaze-delayed-reverb--symphonic-wash)
   - [4. Infinity — Variable-Clock Shoegaze Reverb & Eternal Hold](#4-infinity--variable-clock-shoegaze-reverb--eternal-hold)
   - [5. Murmur — Continuous Microlooper & Spatial Return](#5-murmur--continuous-microlooper--spatial-return)
   - [6. TriFuzz — Classic Stereo Triangle Fuzz](#6-trifuzz--classic-stereo-triangle-fuzz)
   - [7. Sieve — Vintage Dual-Tap Digital Delay & VCO Modulation](#7-sieve--vintage-dual-tap-digital-delay--vco-modulation)
   - [8. Lush — Vintage Lo-Fi Delay, Shimmer & Multivoice Haze](#8-lush--vintage-lo-fi-delay-shimmer--multivoice-haze)
4. [Recommended Pedalboard Chain Recipes](#4-recommended-pedalboard-chain-recipes)

---

## 1. Installation & Quick Start Guide

### ⚠️ Golden Rule Before Flashing:
**Always perform a complete backup of your pedal's patches and effects** before uploading any custom `.ZDL` files. Use standard community tools such as *Zoom Effect Manager (ZEM)* or *Zoom Firmware Editor*. Never disconnect the USB cable during transfer.

### Why do all effects appear under the DELAY category?
In the Zoom MultiStomp firmware architecture, the **Delay** category (Group ID 8) provides the largest dedicated memory arena and full compatibility for extended parameter edit handlers (knobs 4 through 9). Regardless of whether an effect is a fuzz (`TriFuzz`), a microlooper (`Murmur`), or an ambient reverb (`SoftFoc`, `Infinity`), **they will always be found in the DELAY group on the pedal's display**.

### Included `.ZDL` binary files (Wave 2):
1. `LostFnd.ZDL` (`fxid: 523 / 0x020B`) &mdash; Dual-channel multi-effect with 5 modes & flexible routing.
2. `Tunnel.ZDL` (`fxid: 517 / 0x0205`) &mdash; Cyclic ambient drone generator with 4 motion modes and Hold.
3. `SoftFoc.ZDL` (`fxid: 521 / 0x0209`) &mdash; Classic 90s shoegaze reverb, echo, and symphonic ensemble.
4. `Infinity.ZDL` (`fxid: 520 / 0x0208`) &mdash; Variable-clock shoegaze reverb with flanger, saturation, and Eternal Hold.
5. `Murmur.ZDL` (`fxid: 509 / 0x01FD`) &mdash; Continuous capture microlooper (Tape/Stretch) + Reverb/Delay return.
6. `TriFuzz.ZDL` (`fxid: 512 / 0x0200`) &mdash; Classic stereo triangle-style fuzz with rich sustain.
7. `Sieve.ZDL` (`fxid: 500 / 0x01F4`) &mdash; Vintage dual-tap digital delay with VCO clock modulation and Hold.
8. `Lush.ZDL` (`fxid: 498 / 0x01F2`) &mdash; Vintage lo-fi digital delay with shimmer pitch, chorus haze, and Hold.

---

## 2. Quick Reference Matrix / Knob Cheat Sheet

| Effect | Sonic Inspiration | Chain Role | Display Knobs | Output / Notes |
|---|---|---|---|---|
| **LostFnd** | Chase Bliss Lost + Found | Dual-Channel Multi-FX | `ModeA`, `TimeA`, `ModA`, `ModeB`, `TimeB`, `ModB`, `Route`, `Blend`, `Mix` | 5 modes x 2 channels |
| **Tunnel** | Hologram Microcosm (Tunnel) | Cyclic Ambient Drone | `Mode`, `Time`, `Act`, `Repts`, `Shape`, `Tone`, `Hold`, `Dir`, `Mix` | 4 modes + Hold |
| **SoftFoc** | Yamaha FX500 (Soft Focus) | 90s Shoegaze Wash | `Mix`, `Decay`, `Level`, `Echo`, `Regen`, `Tone`, `Symph`, `Rate`, `Depth` | Reverb + Echo + Ensemble |
| **Infinity** | Pedal Partners Mesmeriser | Infinite Shoegaze Reverb | `Mode`, `Immerse`, `Blend`, `Nostalg`, `Essence`, `Saturat`, `Eternal`, `Width`, `Level` | Variable clock + Eternal |
| **Murmur** | Tape / Granular Microlooper | Reactive Looper + Space | `Clock`, `Loop`, `LMode`, `Length`, `LMod`, `WMode`, `Time`, `WMod`, `Mix` | Listen -> Play -> Dub |
| **TriFuzz** | Classic Triangle Muff | Stereo Sustain Fuzz | `Sustn`, `Tone`, `Level` | Simple 3-knob wall of fuzz |
| **Sieve** | Lexicon Prime Time 93 | Dual-Tap Vintage Delay | `TimeA`, `TimeB`, `Multiply`, `Regen`, `Rolloff`, `Depth`, `Rate`, `Mix`, `Width` | Dual taps + VCO clock |
| **Lush** | Boss PS-2 / Blush | Lo-Fi Delay + Shimmer | `Drift`, `Cascade`, `Blend`, `Shimmer`, `Pitch`, `Haze`, `Hold`, `PanDepth` | Shared clock + Hold |

---

## 3. Deep Dive Effect Manuals

---

### 1. LostFnd — Dual-Channel Ambient Multi-Effect

#### Sound Concept & Profile
Inspired by the **Chase Bliss Lost + Found**, LostFnd brings two independent, simultaneous processing channels (**Channel A** and **Channel B**) inside a single MultiStomp slot—allowing parallel, series, and spilled textures that a standard single-effect slot cannot achieve. Each channel offers 5 distinct sonic engines:
- **Reson:** Sympathetic harmonic resonator (4 stereo tuned string-like resonators).
- **Ping:** Pinging phaser with spectral skew.
- **Grain:** Rhythmic granular tumbler with pitch motion.
- **Swell:** Orchestral volume swell & pitch repeater.
- **Space:** Slow ambient reverb with lo-fi tape flutter and cassette warmth.

#### Controls (3 Pages)
- **ModeA / ModeB (0–100):** Selects one of the 5 modes for Channel A and Channel B (`0–19` Reson, `20–39` Ping, `40–59` Grain, `60–79` Swell, `80–100` Space).
- **TimeA / TimeB (0–100):** Primary time, pitch, or speed control for each channel.
- **ModA / ModB (0–100):** Secondary texture, resonance, or feedback control for each channel.
- **Route (0–100):** Selects internal routing (`A -> B`, `A + B` parallel, `B -> A`, `Spill A`, `Spill B`) with optional end-of-chain Glue compression (`50–100`).
- **Blend (0–100):** Balance between Channel A and Channel B.
- **Mix (0–100):** Global dry/wet balance (0 = pure dry bypass).

#### Suggested Presets
| Preset | ModeA | TimeA | ModA | ModeB | TimeB | ModB | Route | Blend | Mix |
|---|---|---|---|---|---|---|---|---|---|
| **Lost Tape Space (Default)** | 10 (Reson) | 45 | 55 | 90 (Space) | 55 | 50 | 65 | 50 | 50 |
| **Parallel Grain + Swell** | 50 (Grain) | 60 | 50 | 70 (Swell) | 40 | 65 | 30 | 50 | 60 |
| **Ambient Ping Cathedral** | 30 (Ping) | 50 | 60 | 90 (Space) | 75 | 70 | 10 | 45 | 55 |

---

### 2. Tunnel — Cyclic Drone & Reactive Ambient Loop

#### Sound Concept & Profile
Inspired by the Tunnel mode of the **Hologram Microcosm**, Tunnel continuously listens to the last moments you played and transforms them into an evolving, cyclic ambient drone. Your dry guitar remains in full stereo while the drone blooms underneath.

#### Controls
- **Mode (0–100):** 4 motion behaviors: **A** (`0–24`, gentle length drift), **B** (`25–49`, half-speed read with moving low-pass), **C** (`50–74`, bandpass-filtered drone), **D** (`75–100`, reactive to pick attacks).
- **Time (0–100):** Modulation/movement speed (0.25 to 8 seconds).
- **Act (0–100):** Depth of the mode's motion/modulation.
- **Repts (0–100):** Decay time / RT60 of the drone (0.25 to 20 seconds).
- **Shape (0–100):** Contour rise/fall balance.
- **Tone (0–100):** Low-pass filter on the wet drone return.
- **Hold (0–100):** Values &ge; 50 freeze the current drone bank indefinitely.
- **Dir (0–100):** Forward (`<50`) or Reverse (`>=50`) playback direction.
- **Mix (0–100):** Linear dry/wet blend.

#### Suggested Presets
| Preset | Mode | Time | Act | Repts | Shape | Tone | Hold | Dir | Mix |
|---|---|---|---|---|---|---|---|---|---|
| **Half-Speed Fog (Default)** | 37 (B) | 55 | 55 | 65 | 50 | 65 | 0 | 0 | 40 |
| **Reverse Bandpass Pad** | 60 (C) | 40 | 65 | 80 | 50 | 55 | 0 | 75 | 50 |
| **Attack-Reactive Swell** | 85 (D) | 30 | 70 | 70 | 60 | 75 | 0 | 0 | 45 |

---

### 3. SoftFoc — 90s Shoegaze Delayed Reverb & Symphonic Wash

#### Sound Concept & Profile
Inspired by the legendary **Yamaha FX500 "Soft Focus" (Preset 40)**—the unmistakable dream-pop and shoegaze sound heard across classic 90s records. SoftFoc combines compression, sculpting EQ, twin rhythmic echoes, a dense reverb tank, and a lush post-reverb symphonic ensemble chorus.

#### Controls
- **Mix (0–100):** Global dry/wet balance (`100` for full classic rack wash, `40` for clearer dry pick attack).
- **Decay (0–100):** Reverb tail duration.
- **Level (0–100):** Master output level (`50` = unity gain).
- **Echo (0–100):** Pre-delay / echo balance feeding into the reverb.
- **Regen (0–95):** Echo repeat feedback.
- **Tone (0–100):** Brightness of the reverb wash.
- **Symph (0–100):** Mix amount of the post-reverb symphonic ensemble chorus (`0` = bypasses ensemble).
- **Rate (0–100):** Modulation speed of the ensemble.
- **Depth (0–100):** Modulation excursion depth.

#### Suggested Presets
| Preset | Mix | Decay | Level | Echo | Regen | Tone | Symph | Rate | Depth |
|---|---|---|---|---|---|---|---|---|---|
| **SF Reference (Full Wash)** | 100 | 50 | 50 | 70 | 72 | 50 | 55 | 50 | 75 |
| **SF Play (With Dry Attack)** | 40 | 50 | 50 | 70 | 72 | 50 | 55 | 50 | 75 |
| **Slow Cathedral Ensemble** | 65 | 80 | 50 | 55 | 60 | 45 | 70 | 35 | 80 |

---

### 4. Infinity — Variable-Clock Shoegaze Reverb & Eternal Hold

#### Sound Concept & Profile
Inspired by the **Mesmeriser** shoegaze reverb, Infinity lets you stretch and degrade a dense ambient space by lowering its virtual clock rate—creating darker, pitch-shifted, lo-fi tails—while offering a pre-reverb flanger, warm saturation, and an **Eternal** capture layer so you can hold a frozen pad and keep playing live with reverb over top.

#### Controls
- **Mode (0–100):** **Shoegaze** (`0–32`, finite cloud), **Blossom** (`33–66`, diffused bloom), **Infinite** (`67–100`, massive sustained tail).
- **Immerse (0–100):** Reverb size and decay time.
- **Blend (0–100):** Dry/wet mix (`0` = dry stereo, `100` = full wet).
- **Nostalg (0–100):** Pre-reverb flanger (`0` = off; above `50` adds lush resonance).
- **Essence (0–100):** Virtual clock rate—lowering it slows down, darkens, and stretches the space.
- **Saturat (0–100):** Warm analog-style saturation on the wet signal only.
- **Eternal (0–100):** Moving from **Live** (`0–49`) to **Hold** (`50–100`) captures and sustains a continuous pad layer while live playing continues through the reverb.
- **Width (0–100):** Stereo width of the wet signal (`0` = mono).
- **Level (0–100):** Master output level (`50` = unity).

#### Suggested Presets
| Preset | Mode | Immerse | Blend | Nostalg | Essence | Saturat | Eternal | Width | Level |
|---|---|---|---|---|---|---|---|---|---|
| **Gaze Wall** | 0 | 60 | 100 | 15 | 75 | 45 | 0 | 75 | 50 |
| **Soft Bloom** | 50 | 55 | 70 | 30 | 80 | 10 | 0 | 80 | 50 |
| **Slow Bloom** | 50 | 75 | 85 | 40 | 35 | 20 | 0 | 75 | 50 |
| **Long Sky** | 100 | 85 | 55 | 20 | 70 | 5 | 0 | 85 | 50 |

---

### 5. Murmur — Continuous Microlooper & Spatial Return

#### Sound Concept & Profile
Murmur is a continuous-capture microlooper paired with a stereo spatial return. Keep `Loop` in **Listen**, play a phrase, and switch to **Play** to freeze that moment—then warp it with varispeed **Tape** tricks or **Stretch** granular scrubbing, all feeding into a stereo **Reverb** or **Delay**.

> **Workflow Tip:** Loop audio is temporary and not saved in presets. Always start in **Listen** (`0–32`), play a phrase, then switch to **Play** (`33–65`) or **Dub** (`66–100`).

#### Controls
- **Clock (0–100):** Master clock (`1/4x`, `1/2x`, `1x`). Lowering it slows and degrades both the loop and the spatial tail together.
- **Loop (0–100):** **Listen** (`0–32`, captures input), **Play** (`33–65`, loops captured slice), **Dub** (`66–100`, overdubs clean input).
- **LMode (0–100):** **Tape** (`0–49`, speed/direction) or **Stretch** (`50–100`, dual-window granular scan).
- **Length (0–100):** Loop window length (Tape) or grain size (Stretch).
- **LMod (0–100):** Tape speed/direction (reverse, stop, half/double speed) or Stretch scan speed/direction.
- **WMode (0–100):** Spatial engine: **Reverb** (`0–49`) or **Delay** (`50–100`).
- **Time (0–100):** Reverb size/decay or Delay time.
- **WMod (0–100):** Reverb density or Delay feedback.
- **Mix (0–100):** Spatial return amount (in Listen, also controls how much wet prints into the capture).

#### Suggested Presets
| Preset | Clock | Loop | LMode | Length | LMod | WMode | Time | WMod | Mix |
|---|---|---|---|---|---|---|---|---|---|
| **Half-Speed Tape Ambient** | 50 | 0 (Listen) | 0 (Tape) | 80 | 60 | 0 (Rev) | 70 | 65 | 45 |
| **Reverse Granular Cloud** | 100 | 0 (Listen) | 75 (Strch) | 60 | 25 | 0 (Rev) | 60 | 55 | 50 |
| **Dub Delay Microloop** | 100 | 0 (Listen) | 0 (Tape) | 50 | 75 | 75 (Dly) | 55 | 60 | 40 |

---

### 6. TriFuzz — Classic Stereo Triangle Fuzz

#### Sound Concept & Profile
Inspired by the iconic early-70s **Triangle Big Muff** fuzz, TriFuzz delivers singing sustain, thick low-end weight, and smooth harmonic compression—built in true stereo so it sits effortlessly in stereo chains or after stereo modulation/reverbs.

#### Controls
- **Sustn (0–100):** Gain and fuzz saturation amount.
- **Tone (0–100):** Classic scooped-mid tilt tone stack (`0` = dark/heavy wool, `50` = balanced, `100` = bright/cutting).
- **Level (0–100):** Output master volume.

#### Suggested Presets
| Preset | Sustn | Tone | Level | Character |
|---|---|---|---|---|
| **Classic 70s Lead** | 55 | 50 | 35 | Singing, balanced sustain (default). |
| **Shoegaze Wall** | 85 | 60 | 30 | Massive saturation for stacking after Shields or SoftFoc. |
| **Bass / Sludge Wool** | 75 | 25 | 40 | Thick, dark low-end fuzz. |

---

### 7. Sieve — Vintage Dual-Tap Digital Delay & VCO Modulation

#### Sound Concept & Profile
Inspired by the legendary **Lexicon Prime Time Model 93** studio delay, Sieve recreates the magic of a fixed-memory digital delay whose time and fidelity are governed by a shared variable clock—plus two independent delay taps, `Multiply` range scaling, VCO pitch modulation, and **Repeat Hold**.

#### Controls
- **TimeA / TimeB (0–100):** Independent delay offsets for Tap A and Tap B.
- **Multiply (0–100):** Clock divider (`1x`, `2x`, `4x`, `8x`)—higher multipliers extend delay time while naturally warming and narrowing the bandwidth.
- **Regen (0–100):** Feedback amount. Values above `90` engage **Repeat Hold**, looping the buffer indefinitely.
- **Rolloff (0–100):** High-frequency damping inside the feedback loop.
- **Depth (0–100):** VCO clock modulation depth (chorus, vibrato, and tape-like pitch drift).
- **Rate (0–100):** LFO modulation rate.
- **Mix (0–100):** Analog-style dry / wet blend.
- **Width (0–100):** Stereo separation (`0` = mono-summed taps, `100` = Tap A hard Left / Tap B hard Right).

#### Suggested Presets
| Preset | TimeA | TimeB | Multiply | Regen | Rolloff | Depth | Rate | Mix | Width |
|---|---|---|---|---|---|---|---|---|---|
| **Prime Dual Chorus/Delay** | 31 | 59 | 0 (1x) | 50 | 60 | 35 | 25 | 40 | 100 |
| **Lo-Fi 4x Ambient Echo** | 45 | 80 | 60 (4x) | 65 | 45 | 20 | 15 | 45 | 80 |
| **Repeat Hold Texture** | 35 | 70 | 30 (2x) | 95 | 55 | 15 | 20 | 50 | 100 |

---

### 8. Lush — Vintage Lo-Fi Delay, Shimmer & Multivoice Haze

#### Sound Concept & Profile
Inspired by the classic 80s **Boss PS-2** and **Blush** shoegaze delay, Lush ties delay time and sample rate together on a single `Drift` knob. Short delays stay crisp and bright; long delays drop the sample rate into gritty, warm lo-fi territory—topped off with ascending/descending **Shimmer**, a 3-voice **Haze** chorus, **Hold**, and automatic stereo panning.

#### Controls
- **Drift (0–100):** Delay time & sample rate together (`70–100` = short & clean; `0–30` = long & lo-fi).
- **Cascade (0–100):** Feedback (`92+` sustains/oscillates with warm vintage compression).
- **Blend (0–100):** Dry/wet mix.
- **Shimmer (0–100):** Mix of the pitch-shifted tap fed into the delay/feedback loop.
- **Pitch (0–100):** Shimmer pitch (`0` = -1 octave, `50` = unison, `100` = +1 octave).
- **Haze (0–100):** Blends in 3 slowly modulated chorus voices inside the delay.
- **Hold (0–100):** Values &ge; 50 freeze the delay buffer into an endless loop while Haze and Shimmer keep moving.
- **PanDepth (0–100):** Stereo ping-pong pan depth (`0` = mono-safe, `100` = full stereo pan).

#### Suggested Presets
| Preset | Drift | Cascade | Blend | Shimmer | Pitch | Haze | Hold | PanDepth |
|---|---|---|---|---|---|---|---|---|
| **Shoegaze Haze Delay** | 55 | 55 | 40 | 0 | 100 | 65 | 0 | 80 |
| **Ascending Shimmer Cloud** | 40 | 75 | 45 | 50 | 100 | 40 | 0 | 100 |
| **Lo-Fi Cassette Hold** | 20 | 60 | 50 | 20 | 0 | 50 | 60 | 50 |

---

## 4. Recommended Pedalboard Chain Recipes

Combine Wave 2 (and Wave 1!) inside your MultiStomp's 6-slot chain:

### Recipe 1: Ultimate 90s Shoegaze Cathedral
```
[Guitar] ──► TriFuzz ──► SoftFoc ──► Infinity ──► [Stereo Out]
```
*TriFuzz lays down a thick wall of sustain, SoftFoc smears it with classic FX500 ensemble wash, and Infinity adds an Eternal hold pad underneath.*

### Recipe 2: Experimental Glitch & Lost Ambient
```
[Guitar / Synth] ──► Murmur (Microloop) ──► LostFnd (Reson + Space) ──► Tunnel ──► [Stereo Out]
```
*Capture a quick riff in Murmur, split it through LostFnd's dual resonant/space channels, and let Tunnel turn the decay into a shifting drone.*

### Recipe 3: Vintage Rack & Lo-Fi Shimmer
```
[Guitar] ──► Sieve (Dual-Tap) ──► Lush (Shimmer + Haze) ──► [Stereo Out]
```
*Studio dual-tap rhythms feeding into Lush's lo-fi ascending shimmer and stereo panning.*

---
*Created with care for **Reddit (`r/zoommultistomp`)** & **Facebook MultiStomp Groups**.*  
*Watch demos on Instagram: [@no_identifier_music](https://www.instagram.com/no_identifier_music/) &bull; Support on [Ko-fi](https://ko-fi.com/marcfuentes)*
