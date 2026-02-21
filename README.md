# SkyMind Autonomous Drone Simulation and Vision System

SkyMind is a cinematic, real-time autonomous drone simulation and computer vision prototype built using Three.js and YOLOv8. It demonstrates realistic drone physics, autonomous navigation, obstacle avoidance, and live object detection in a simulated urban environment.

This project combines 3D simulation, autonomous control logic, and AI vision to create a realistic autonomous drone platform prototype.

---

# Overview

SkyMind simulates a fully autonomous quadcopter operating inside a procedurally generated city environment. The drone performs autonomous takeoff, hovering, patrol navigation, and obstacle avoidance using simulated lidar sensing.

The system also includes a real-time vision module powered by YOLOv8 for object detection using a live camera feed.

The simulation is fully browser-based and runs without any backend.

---

# Features

## Autonomous Drone Simulation

- Fully autonomous drone behavior
- Automatic takeoff, hover, and patrol
- Real-time obstacle detection and avoidance
- Physics-based motion and smooth navigation
- State machine driven autonomy
- Realistic propeller animation

## Realistic 3D Environment

- Procedural city generation
- Buildings, roads, and infrastructure
- Moving cars with autonomous motion
- Trees and environmental objects
- Birds and atmospheric elements
- Realistic sky, lighting, and fog
- Physically based rendering

## Multi Camera System

Three camera modes:

- City Overview Mode
- Chase Camera Mode
- First Person FPV Mode

Smooth transitions between modes.

## Lidar-Based Obstacle Detection

- Multi-ray lidar simulation
- Forward obstacle detection
- Automatic rerouting and avoidance
- Real-time telemetry and reporting

## Real-Time Telemetry Interface

Displays:

- Altitude
- Speed
- Camera mode
- Obstacle detection status
- Drone state
- Target position
- Event logs

## AI Vision System

Real-time object detection using YOLOv8:

- Live camera detection
- Real-time inference
- Bounding box visualization
- Autonomous perception prototype

---

# Technologies Used

## Simulation

- Three.js
- WebGL
- JavaScript ES Modules
- Physically Based Rendering
- Procedural generation

## Vision

- Python
- OpenCV
- Ultralytics YOLOv8

## Rendering and Graphics

- ACES Filmic tone mapping
- Physically correct lighting
- Shadow mapping
- Procedural sky system

---

# Project Structure

SkyMind/
│
├── prototypecameraangle.html     # Autonomous drone simulation
├── Proto.py                      # YOLOv8 vision prototype
│
├── README.md

---

# How to Run the Simulation

Step 1  
Download or clone the repository

Step 2  
Open the simulation file:

prototypecameraangle.html

Step 3  
Open in a modern browser such as Chrome, Edge, or Firefox

No installation required.

---

# Camera Controls

Keyboard controls:

1 → City Overview Camera  
2 → Chase Camera  
3 → FPV Camera  

Mouse controls (City mode):

Drag → Rotate camera  
Scroll → Zoom  
Right click → Pan  

---

# How to Run Vision System

Install dependencies:

pip install ultralytics opencv-python

Run the vision prototype:

python Proto.py

The system will open the camera and perform real-time object detection.

---

# Autonomous Drone Capabilities

- Autonomous takeoff
- Hover stabilization
- Patrol navigation
- Real-time obstacle avoidance
- Autonomous rerouting
- Continuous patrol loop

---

# Simulation Capabilities

- Realistic drone physics
- Procedural city environment
- Moving real-world entities
- Multi-camera cinematic system
- Real-time telemetry display
- Lidar-based obstacle detection

---

# Vision Capabilities

- Real-time object detection
- Live camera processing
- Bounding box rendering
- AI perception prototype for autonomous drones

---

# Use Cases

- Autonomous drone research
- AI robotics simulation
- Computer vision prototyping
- Drone navigation testing
- Simulation-based AI training
- Educational demonstrations
- Portfolio and project showcase

---

# Future Improvements

- Path planning algorithms (A*, RRT)
- SLAM integration
- GPS simulation
- Real drone hardware integration
- Web-based vision integration
- Reinforcement learning support

---

# License

This project is intended for educational, research, and demonstration purposes.

---

# Author

Varshith Kumar  
SkyMind Autonomous Systems Prototype
