# Minimal Face Detection with OpenCV

This project demonstrates simple face detection using Python and OpenCV. It detects faces in images or from your webcam using Haar cascades.

## Setup

1. Install Python 3.x if not already installed.
2. Install required packages:
   ```
   pip install -r requirements.txt
   ```

## Usage

- To detect faces in an image:
  ```
  python detect_faces.py --image path_to_image.jpg
  ```

- To use your webcam for live face detection:
  ```
  python detect_faces.py --webcam
  ```

## Files
- `detect_faces.py`: Main script for face detection
- `requirements.txt`: Python dependencies

## Notes
- Uses OpenCV's Haar cascade for face detection.
- Simple and easy to run.
