# 🎹 Webcam Piano — Interactive Motion-to-Music Synthesiser

A browser-based interactive audiovisual project that transforms webcam motion into music using a grid system and pitch mapping.

## 🚀 Live Demo  
https://roxanne007.github.io/Webcam-Piano/

## 🎥 What It Does  
This project uses your webcam to detect motion and translates it into sound. It overlays a dynamic grid and plays musical notes based on where movement is detected:

- Horizontal position controls **pitch**
- Vertical position controls **volume**
- Colourful animated rectangles appear in response to movement
- Includes a **threshold slider** to adjust motion sensitivity

## 🧠 How It Works

- Captures webcam feed in real-time using `p5.js`
- Compares current and previous frames to detect movement
- Applies threshold filtering to isolate motion areas
- Splits the canvas into a grid using a `Grid` class
- Each cell plays a note (via `p5.MonoSynth`) when motion is detected
- Notes differ in pitch (x-axis) and volume (y-axis)

## 🎛️ Controls

- **Threshold Slider**: Adjust sensitivity to movement
- **Real-Time Feedback**: See grid rectangles light up and hear notes play as you move

## 🧩 Project Structure

Webcam-Piano/
├── index.html # Loads webcam, grid, and sketch
├── sketch.js # Core logic: video processing, audio, grid
├── Grid.js # Grid class that maps movement to sound
└── libraries/
├── p5.min.js
└── p5.sound.min.js


## 🛠️ Built With

- [p5.js](https://p5js.org/)
- [p5.sound](https://p5js.org/reference/#/libraries/p5.sound)
- JavaScript + HTML5

## 🎨 Customisation Ideas

- Add a toggle for sound on/off
- Display note names or frequency labels
- Record and playback generated music
- Use different synth types or audio effects
- Add visual trails, colours, or waveform displays


## 📬 Credits  
Created by **Roxanne-Mary Bell**  
Inspired by creative coding and interactive media art.

---

_👋 Move, wave, dance – and let your webcam play music with you._
