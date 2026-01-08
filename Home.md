Welcome to the SkyTrack wiki!

Sky Track — Aircraft Detection System
Overview

Sky Track is an educational aircraft detection system designed to demonstrate how computer vision and AI can identify airborne objects using only a standard webcam. The project exists to explore real-world applications such as object detection, classification, and basic tracking, without the need for specialized hardware.

Sky Track showcases how modern algorithms can be trained or adapted to detect aircraft at low cost, making it an ideal reference project for students, hobbyists, and researchers learning about computer vision.

Key Features

Aircraft Detection: Automatically detects aircraft in the camera frame using AI-based computer vision.

Target Locking: After detecting a valid aircraft, the system can lock onto the target and follow it through the frame.

Lightweight Setup: Works with a normal USB webcam—no additional sensors or equipment required.

Real-Time Processing: Performs detection and tracking with minimal latency.

Open Educational Purpose: Focused on helping learners understand object detection workflows and system design.

GNU License (Open Source): Users are free to improve, modify, and distribute the project according to the GNU License terms.

Goal of the Project

The main goal is not military or industrial use, but rather education, experimentation, and research. Sky Track helps users understand how:

Machine learning models are integrated into camera pipelines

Object detection works in real time

Tracking and target locking are implemented in software

Affordable hardware can be used for vision-based sensing

How It Works (Conceptually)

Sky Track processes the camera feed frame-by-frame, running object detection to identify aircraft-like shapes or signatures. Once confirmed, the software can:

Draw bounding boxes around the target

Predict its movement

Maintain lock on the detected aircraft

Update tracking until the object leaves the frame

Future versions may include:

Multi-target tracking

Classification (aircraft type/categories)

Telemetry estimation (speed/angle/distance)

Better ML model training and optimization

Technology & Tools

Sky Track may use/may be compatible with:

OpenCV (image processing & camera interface)

TensorFlow / PyTorch / ONNX models (object detection)

NumPy / SciPy (data pipelines)

Webcam / USB Camera Modules (live capture)

Exact stack depends on version and implementation choices.

Use Cases (Educational)

Computer Vision learning demonstrations

Software + hardware integration labs

AI model experimentation

Research prototyping

Open-source aviation-tracking experiments

License

Sky Track is released under the GNU License, allowing free use, study, modification, and redistribution under the same terms. Users are encouraged to contribute improvements.

Project Status

Sky Track is currently in active development. Contributions, issue reports, and feature suggestions are welcome.

Future Extensions

Potential planned or community-requested features include:

Aircraft recognition categories

Multi-camera support

Improved UI for tracking visualization

Data logging

Simulation / replay mode

Web dashboard or API interface

Disclaimer

This project is for educational and learning purposes only. It is not intended for aviation control, defense purposes, or commercial surveillance systems.

Dushshantha Rajkumar 2025 Ceyntax Technologies | www.ceyntax.com
