
# Spellweaver · 结印

*Who needs a wand when magic lies in your fingertips? Weave ancient hand seals, chain gestures, and unleash spells with your own hands.*

[🎮 Play Now](https://helennnzmay.github.io/Spellweaver/)


## Overview

Spellweaver is an interactive fantasy game inspired by Chinese cultivation mythology, Taoist hand seals, and the Five Elements (五行).

Through real-time computer vision, players transform physical hand movements into digital spells, explore different cultivation paths, and master elemental combinations.

## Two Gameplay Modes

| | Five Elements · 五行法诀 | Flow Casting · 流式施法 |
| --- | --- | --- |
| Interaction | Sequential gestures | Continuous two-handed movements |
| Casting | Time-limited seal combinations | Energy accumulation and release |
| Learning | Seal guide and spellbook | Animated gesture demonstrations |
| Technical Focus | Temporal sequence matching | Continuous gesture interaction |

## Key Features

- Real-time webcam-based hand tracking
- Geometric hand gesture recognition
- Five-element generation and restriction mechanics
- Three cultivation paths: Righteous, Demonic, and Chaos
- Elemental combos and cultivation progression
- Procedural spell effects and particle animations
- Interactive gesture tutorials
- Keyboard-based alternative controls

## Technical Implementation

### Computer Vision

- MediaPipe Hand Landmarker
- Geometric landmark-based gesture classification
- Temporal gesture validation
- Sequential and continuous gesture matching

### Graphics & Audio

- HTML5 Canvas
- Procedural particle systems
- Real-time visual feedback
- Web Audio API for synthesized sound effects

### Application Logic

- Event-driven interactions
- Game state management
- Elemental combination rules
- Gesture-based spell activation

## Project Structure

| File | Purpose |
| --- | --- |
| index.html | Gameplay mode selection |
| five-elements.html | Sequential gesture-based prototype |
| flow-casting.html | Continuous gesture-based prototype |

## Development Approach

Spellweaver is an independent AI-assisted development project exploring alternative gesture interaction mechanisms, creative computing, rapid prototyping, and real-time visual feedback.

It is distinct from Jieyin, my Python-based CMU 15-112 Term Project, which I implemented step by step with AI-assisted learning and troubleshooting.

## How to Play

1. Open the live demo in a modern browser.
2. Select a gameplay mode.
3. Enable camera access to use gesture controls.
4. Follow the in-game instructions to cast spells.

Keyboard and on-screen controls are also available.

The original gameplay interfaces are in Chinese. Internet access is required to load the external MediaPipe library and pretrained hand-tracking model.

## External Resources

- MediaPipe Tasks Vision
- Google Fonts

## Author

**Helen (Hengxuan) Zhou**

Statistics & Machine Learning  
Carnegie Mellon University

Independent Project · 2026
