# NeuroMotion AI – Hands-Free Cursor Control

An AI-powered hands-free computer interaction system that allows users to control their mouse cursor using real-time hand gestures captured through a webcam.

The project uses **Python, OpenCV, MediaPipe and PyAutoGUI** to detect hand landmarks, recognize gestures and translate them into mouse actions.

## Features

- Real-time hand tracking using a webcam.
- Gesture-based cursor movement and control.
- Mouse clicking, dragging and scrolling.
- Double-click functionality.
- Zoom in and zoom out gestures.
- Visual gesture demonstrations.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| OpenCV | Webcam and image processing |
| MediaPipe | Hand landmark detection |
| PyAutoGUI | Mouse and keyboard automation |

## Project Structure

```text
NeuroMotion-AI/
├── app.py
├── controller.py
├── requirements.txt
├── demo/
└── README.md
```

- `app.py` – Main application logic and webcam processing.
- `controller.py` – Handles cursor movement and mouse actions.
- `requirements.txt` – Required Python dependencies.
- `demo/` – Demonstration files.

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/AbhishekHC04/Neuromotion-AI-Hands-free-cursor-control.git
cd Neuromotion-AI-Hands-free-cursor-control
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

## How to Run

Make sure your webcam is connected and run:

```bash
python app.py
```

The application will start capturing webcam video and detecting hand gestures to control the mouse cursor.

## Supported Hand Gestures

| Gesture | Mouse Action |
|---|---|
| Raise all fingers | Move cursor |
| Close thumb, raise other fingers | Freeze cursor |
| Make a fist | Drag and drop |
| Raise index finger | Right-click |
| Raise middle finger | Left-click |
| Raise index and middle fingers | Double-click |
| Move index and middle fingers towards screen | Scroll up |
| Move index and middle fingers away from screen | Scroll down |
| Pinch index finger and thumb | Zoom in |
| Spread index finger and thumb | Zoom out |

## Demo

The project includes gesture demonstration images and GIFs showing how the system translates hand movements into mouse actions.

**Demo GIF:**

![NeuroMotion AI Demo](https://user-images.githubusercontent.com/129029089/227974020-4e8c81a3-ef4f-47c8-ab46-f6737d15e4b8.gif)

## How It Works

1. The webcam captures real-time video.
2. OpenCV processes the video frames.
3. MediaPipe detects hand landmarks.
4. The application identifies gestures using hand landmark positions.
5. The controller maps recognized gestures to mouse actions through PyAutoGUI.

## Limitations

- Supports controlling a single mouse cursor.
- Performance may be affected by poor lighting conditions.
- Currently does not support simultaneous multi-hand gesture control.

## License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

---

**Developed and maintained by Abhishek HC.**
