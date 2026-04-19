# 💌 Wax & Words — Love Letter Generator

> **VishwaNova 2026 · National Level Weboreel AI Hackathon**

Some things are better said with the right words... Let our algorithms find them for you. A highly aesthetic, interactive weboreel that accepts trait inputs and procedurally generates a customized love letter across 5 drastically different writing tones. 

## ✨ Features

- 🌹 **CSS Plant Life**: The hook page features a fully CSS-drawn procedural Rose illustration that sways with keyframe animations, backed by a continuous HTML5 Canvas loop of falling rose petals.
- 📜 **Interactive Tone Selection**: Users can choose from 5 different "styles" (Classic, Shakespeare, Bollywood, Gamer, Sci-Fi) by clicking responsive CSS Wax Seal buttons that play distinct physical "Stamping" audio cues.
- ✉️ **3D Envelope Unfold**: The letter reveal is wrapped in a geometric CSS envelope drawing where the 50% polygon flap folds upward into the Z-axis via `rotateX(180deg)`. The letter paper then physically slides up from beneath it.
- 🖋️ **Procedural Handwriting & Audio**: The generated letter is written procedurally onto the screen character by character while the Web Audio API randomly fires off high-frequency sawtooth bursts creating realistic "pen scratching on paper" Foley effects.
- 💔 **Breakup Mode**: Hitting the "I TAKE IT BACK" button triggers an immediate CSS theme inversion. The letter deletes itself and aggressively rewrites into a savage breakup format using monospace red text.
- 🧺 **Community Clothesline**: An interactive CSS clothesline where physical envelopes swing gently on a physics curve. Clicking them unseals community-written letters fetched globally.

## 🛠️ Tech Stack

- **HTML5** — Document structure, Canvas particle loop.
- **Vanilla CSS3** — 3D transforms (`rotateX`), advanced clip-paths (Envelopes), CSS drawings (Rose), theme variables.
- **Vanilla JavaScript** — Real-time layout generation, typewriter timing loops, text string template interpolation.
- **Web Audio API** — Real-time synthesized minor-chord piano notes, physical heavy "stamp" hits, and generative high-frequency pen-scratch layers.

## 📸 Try It Out

Simply double-click the `index.html` file to open it in any modern browser. No servers, build steps, or dependencies required.

---

*Built with ❤️ for VishwaNova 2026*
