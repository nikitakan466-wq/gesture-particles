# ✨ AI Gesture Particle System

An interactive 3D particle experience built with **Three.js** and **MediaPipe Hands**. This project uses your webcam to track hand gestures in real-time to manipulate a 3D particle field.

## 🚀 Live Demo
[Insert your GitHub Pages link here after deploying!]

## 🎮 Controls

| Hand | Action | Effect |
| :--- | :--- | :--- |
| **Right Hand** | Move Left $\leftrightarrow$ Right | Change Particle Color |
| **Right Hand** | Pinch $\leftrightarrow$ Open | Expand/Contract Scale |
| **Left Hand** | Pinch (Click) | Switch Shape Template |

### 🌌 Shape Templates
The system cycles through:
`Sphere` $\rightarrow$ `Heart` $\rightarrow$ `Saturn` $\rightarrow$ `Flower` $\rightarrow$ `Fireworks`

## 🛠️ Tech Stack
- **Three.js**: For 3D rendering and particle mathematics.
- **MediaPipe Hands**: For high-fidelity AI hand landmark tracking.
- **HTML5/CSS3**: For the user interface.

## ⚙️ How to Run Locally
1. Clone the repository.
2. Open `index.html` using a local server (e.g., Live Server in VS Code).
3. Allow camera permissions when prompted.