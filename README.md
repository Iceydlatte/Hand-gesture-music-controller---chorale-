# Hand Gesture Music Controller

## Overview

Hand Gesture Music Controller is a computer vision-based application that enables users to control music playback using hand gestures in real time. The system uses a webcam to track hand movements and translates them into control signals for audio playback, creating a touchless and intuitive user experience.

This project demonstrates the practical application of artificial intelligence and computer vision in human-computer interaction.

---

## Features

- Right hand controls playback speed  
- Left hand controls pitch  
- Distance between hands controls volume  
- Fist gesture pauses music  
- Open hand gesture resumes playback  
- Palm flip gesture switches tracks  
- Real-time gesture detection and response  

---

## Technology Stack

- Python  
- OpenCV (video capture and processing)  
- MediaPipe (hand tracking and landmark detection)  
- Librosa (audio processing for pitch and speed control)  
- NumPy (numerical computations)  

---

## System Workflow

1. Capture live video feed from the webcam  
2. Detect and track hand landmarks using MediaPipe  
3. Interpret gestures based on hand position and movement  
4. Map gestures to music control parameters  
5. Process audio output in real time  

---

## Installation

```bash
git clone https://github.com/your-username/hand-gesture-music-controller.git
cd hand-gesture-music-controller
pip install -r requirements.txt
