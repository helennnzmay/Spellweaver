# Spellweaver · 结印

*Who needs a wand when magic lies in your fingertips? Weave ancient hand seals, chain gestures, and unleash spells with your own hands.*

Spellweaver is an independent AI-assisted development project exploring two different approaches to gesture-based interaction through a browser-based fantasy spellcasting game inspired by Chinese cultivation fiction and the five elements.

## Two playable prototypes

| Mode | Interaction | Implementation focus |
| --- | --- | --- |
| **Five Elements (五行法诀)** | Hold distinct seals and complete a defined sequence within a time window. | Geometric gesture classification, timed sequence matching, and elemental combo logic. |
| **Flow Casting (流式施法)** | Gather energy through continuous two-handed movements and release a spell. | Two-hand classification, accumulated gesture state, release detection, and animated guidance. |

Both include elemental spell effects, cultivation progression, faction selection, visual and sound feedback, and camera-free controls.

## Technical implementation

- **Hand tracking:** MediaPipe Tasks Vision Hand Landmarker, using a pre-trained model to detect hand landmarks from webcam input.
- **Gesture interpretation:** Rule-based geometric classification and temporal/sequence logic; the project does not train its own machine learning model.
- **Rendering:** HTML5 Canvas with procedural particles, animated spell effects, and ink-inspired visuals.
- **Audio:** Web Audio API for synthesized feedback.
- **Architecture:** Standalone HTML files with embedded JavaScript and CSS; no server-side application required.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Bilingual selection page linking to both prototypes. |
| `five-elements.html` | Original sequence-based prototype. |
| `flow-casting.html` | Original continuous two-handed casting prototype. |

## How to play

Open the repository's GitHub Pages website and select a mode. The gameplay interfaces are in Chinese.

- To use hand gestures, allow camera access after selecting the in-game camera control.
- If a webcam is unavailable, use the keyboard or on-screen controls described in each prototype.
- Camera use requires a supported browser and a secure context (HTTPS or localhost).
- Internet access is required to load MediaPipe and the model from their external sources. Display fonts are also loaded from Google Fonts.

For local development, serve this directory with a local HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Development approach

This project uses AI-assisted development to explore rapid prototyping, alternative gesture interaction designs, and real-time visual feedback. It is separate from my Python 15-112 Term Project, **Jieyin**, which I implemented step by step during my first semester at CMU with AI-assisted learning and troubleshooting.

## Author

**Helen (Hengxuan) Zhou**  
Statistics & Machine Learning · Carnegie Mellon University  
Independent Project · 2026

## External resources

- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) (library and pretrained hand landmarker model; loaded remotely).
- [Google Fonts](https://fonts.google.com/) (Ma Shan Zheng, Zhi Mang Xing, Noto Serif SC).
