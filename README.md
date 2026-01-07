# Virtual Mouse Control Using Hand Gestures

## Overview

This project implements a gesture-based virtual mouse system that enables real-time cursor control using a standard webcam. By leveraging computer vision and hand landmark detection, the system allows users to perform mouse actions such as movement, clicking, and scrolling without using a physical mouse, improving accessibility and hands-free interaction.

## Key Features

- Real-time hand gesture recognition using a webcam
- Cursor movement, click, and scroll control through gestures
- Hands-free and intuitive interaction
- Designed to improve accessibility for individuals with physical disabilities
- Robust performance under varying lighting and environmental conditions

## Tech Stack

- **Python**
- **OpenCV** – Video capture and image processing
- **MediaPipe** – Hand landmark detection and tracking
- **PyAutoGUI** – Mouse movement and control

## How It Works

1. Captures live video input using OpenCV
2. Detects and tracks hand landmarks using MediaPipe
3. Interprets hand gestures based on landmark positions
4. Maps recognized gestures to mouse actions using PyAutoGUI

## Project Structure

live_mouse_control_using_hand_gestures/
├── main.py # Main application logic and video processing
├── util.py # Gesture recognition and helper functions
├── README.md # Project documentation
└── .gitignore

## Installation

Ensure Python 3.8 or higher is installed, then install the required dependencies:

```bash
pip install opencv-python mediapipe pyautogui

How to Run

Run the application using the following command:

python main.py


Make sure your webcam is enabled and accessible by the system before running the program.

Applications

Hands-free computer interaction

Accessibility support for users with physical disabilities

Touchless control in environments where physical input devices are impractical

Future Enhancements

Support for additional and customizable gestures

Improved gesture accuracy using adaptive thresholds

Multi-hand gesture recognition

Cross-platform optimization and performance tuning
```
