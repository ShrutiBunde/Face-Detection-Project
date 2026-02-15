# Face Detection Alarm System (Python + OpenCV)

## Project Overview

This project implements a real-time face detection system using Python and OpenCV.  
The system captures video from a webcam, detects human faces, and triggers an alarm when a face is detected.

The objective of this project is to demonstrate practical computer vision techniques using Haar Cascade Classifiers.

---

## Problem Statement

Detect human faces in real-time video streams and trigger an alert mechanism when a face is present.

---

## Technologies Used

- Python
- OpenCV (cv2)
- Haar Cascade Classifier
- Threading

---

## Project Structure

Face Detection  
│  
├── assets/  
├── haarcascade/  
│   └──haarcascade_frontalface_default.xml  
├── src/  
│   ├── face_detection.py  
│   └── alarm.py  
├── requirements.txt  
└── README.md  

---

## How It Works

1. The webcam captures live video frames.
2. Each frame is converted to grayscale.
3. Haar Cascade Classifier detects faces.
4. If a face is detected:
   - Bounding box is drawn
   - Alarm is triggered
5. The process runs continuously in real-time.

---

## Running the Project

python src/face_detection.py

Press **Q** to close the webcam window.

---

## Key Features

- Real-time face detection
- Alarm triggering mechanism
- Lightweight classical CV approach
- Efficient performance on low-end systems

---

## Applications

- Basic surveillance systems
- Smart security systems
- Attendance monitoring
- Human presence detection

---

## Limitations

- Sensitive to lighting conditions
- May produce false detections
- Uses classical Haar Cascade instead of deep learning

---

## Future Improvements

- Deep Learning (DNN / CNN based detection)
- Face Recognition
- Multi-face tracking
- Confidence filtering
- Performance optimization

---

## Conclusion

This project demonstrates the implementation of classical computer vision techniques  
for real-time face detection using OpenCV.

It serves as a foundational system for more advanced AI-based vision applications.