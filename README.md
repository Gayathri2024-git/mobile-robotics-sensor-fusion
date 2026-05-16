# 🤖 Mobile Robotics — Probabilistic Sensor Fusion

## Project Overview
A mobile robotics project implementing robot 
localization using Extended Kalman Filter (EKF) 
sensor fusion on a TurtleBot3 Burger robot in 
the Webots simulator. The system integrates 
multiple noisy sensor inputs to accurately 
estimate the robot's position and orientation 
in real time.

## Robot & Simulator
- **Robot:** TurtleBot3 Burger
- **Simulator:** Webots
- **Environment:** Four-walled arena with 
  centred starting position

## Sensors Used
- **GPS** — global position estimation
- **Compass** — orientation/heading estimation
- **Wheel Encoders** — odometry tracking
- **Distance Sensor** — obstacle detection 
  and range measurement

## What I Did
- Implemented Extended Kalman Filter (EKF) 
  for probabilistic sensor fusion
- Integrated GPS, compass, encoder odometry, 
  and distance sensor data
- Managed uncertainty and noise in real-time 
  sensor readings
- Compared EKF estimated pose against true 
  robot pose using Webots Supervisor mode
- Logged EKF performance data to CSV for 
  analysis and evaluation
- Designed robot motion control using 
  differential drive kinematics

## Technical Implementation
- EKF state vector: x position, y position, 
  heading angle (θ)
- Initial covariance matrix set with small 
  uncertainty
- Wheel radius: 0.033m | Wheel base: 0.16m
- Simulation duration: 200 seconds
- Motion model based on differential drive 
  kinematics

## Technologies Used
- Python
- NumPy
- Webots Robot Simulator
- TurtleBot3 Burger robot model
- Extended Kalman Filter (EKF)
- CSV logging for performance analysis

## Files
- **python_controller.py** — Main EKF 
  implementation and robot controller
- **ekf_log.csv** — EKF performance log data
- **TurtleBot3Burger.proto** — Robot model
- **four-walled-centred-again.wbt** — 
  Webots simulation world file

## Key Results
- Successfully fused multiple noisy sensor 
  inputs using EKF to produce accurate 
  robot localization estimates
- Demonstrated significant improvement in 
  position accuracy compared to odometry 
  alone
- Real-time uncertainty handling under 
  real-world robotics constraints

## Course
Mobile Robotics
Master of Applied Computer Science (MACS)
St. Francis Xavier University, 2025
