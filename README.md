# 🚗 Driver Drowsiness Detection System

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.13-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An AI-powered real-time driver drowsiness detection system that monitors driver alertness using computer vision and machine learning to prevent road accidents.

## 🎯 Problem Statement

Road accidents frequently occur due to rash driving, driver fatigue, distraction, and lack of timely alerts, leading to loss of lives and property. This project addresses the critical need for real-time drowsiness detection to improve road safety.

## ✨ Features

### Core Detection Capabilities
- 👁️ **Eye Closure Detection** - Monitors Eye Aspect Ratio (EAR) to detect drowsiness
- 🥱 **Yawning Detection** - Tracks Mouth Aspect Ratio (MAR) to identify fatigue
- 📐 **Head Pose Estimation** - Monitors head position and tilt angles
- ⏱️ **Real-time Monitoring** - Processes video at 30 FPS for instant detection

### Alert System
- 🚨 **Audio Alarms** - 3-second beep alerts when drowsiness detected
- 📺 **Visual Warnings** - On-screen text alerts and warnings
- ⏰ **Progressive Timers** - Shows duration of eyes closed and yawn count
- 🧵 **Non-blocking Alerts** - Threading ensures smooth video performance

### Intelligence Features
- 🎯 **Multi-modal Detection** - Combines eye, mouth, and head tracking
- 📊 **Live Statistics** - Real-time EAR/MAR values and event counters
- 🎨 **Facial Landmark Visualization** - 68-point facial feature tracking
- ⚙️ **Customizable Thresholds** - Adjustable sensitivity settings

## 🛠️ Technologies Used

### AI & Computer Vision
- **OpenCV** - Real-time computer vision and image processing
- **dlib** - Machine learning-based facial landmark detection
- **NumPy** - Numerical computing and array operations
- **SciPy** - Scientific computing and distance calculations

### Algorithms Implemented
- **EAR (Eye Aspect Ratio)** - Mathematical formula for eye closure detection
- **MAR (Mouth Aspect Ratio)** - Algorithm for yawning/fatigue detection
- **PnP (Perspective-n-Point)** - 3D head pose estimation

### Additional Libraries
- **imutils** - Convenience functions for OpenCV
- **winsound** - Audio alert system (Windows)
- **threading** - Non-blocking concurrent processing

## 📋 Prerequisites

- Python 3.11 or higher
- Windows 10/11 (for winsound alarms)
- Webcam or camera device
- ~500 MB disk space for model file

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/Driver-drowsiness-detection.git
cd Driver-drowsiness-detection
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Download Facial Landmark Model
Download the pre-trained model file (~100 MB):
- **Option 1:** [Direct Download](http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2)
- **Option 2:** [GitHub Mirror](https://github.com/italojs/facial-landmarks-recognition/raw/master/shape_predictor_68_face_landmarks.dat)

Extract and place in:
```
Driver-drowsiness-detection/
└── dlib_shape_predictor/
    └── shape_predictor_68_face_landmarks.dat
```

### 4. Run the Application
```bash
python "Driver Drowsiness Detection.py"
```

## 💻 Usage

### Starting the System
1. Ensure your webcam is connected
2. Run the main script
3. Position yourself in front of the camera
4. The system will automatically start monitoring

### Keyboard Controls
- **Q** - Quit the application
- **R** - Reset yawn counter

### Detection Triggers
- **Eyes Closed Alert** - Triggers after eyes closed for 4+ seconds
- **Fatigue Alert** - Triggers after 3 consecutive yawns
- **Visual Warnings** - Displayed in real-time on screen