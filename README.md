# Face Recognition Attendance System

A Python-based attendance management system that uses face recognition to mark attendance automatically.

## Features
- Face detection and recognition using OpenCV and dlib
- Automated attendance marking
- Student dataset management

## Requirements
- Python 3.9
- See requirements.txt for full dependency list

## Setup

1. Clone the repository

git clone https://github.com/tushar-2-5/Face-Recognition-Attendance-System.git
cd Face-Recognition-Attendance-System/FRAS

2. Create and activate a virtual environment

python -m venv env
env\Scripts\activate

3. Install dependencies

pip install -r requirements.txt

4. Run the application

python main.py

## Project Structure
- FRAS/ - Main application code
- FRAS/main.py - Entry point
- FRAS/requirements.txt - Python dependencies
- FRAS/haarcascade_frontalface_default.xml - Haar cascade model for face detection
- Raspberry Pi files/ - Scripts adapted for Raspberry Pi deployment

## License
See LICENSE file for details.
