# Nate Dixon

**Robotics Engineer | Controls, Dynamics & Autonomous Systems**

I am a multidisciplinary robotics engineer with an M.S. in Robotics Engineering and bachelor's degrees in Mechanical Engineering and Robotics Engineering.

My technical interests include robot dynamics, optimization-based control, reinforcement learning, and autonomous systems, with a particular focus on legged and humanoid robotics.

I currently work on autonomous underwater vehicles, contributing to software engineering, system integration, and experimental validation.

## Featured Project

### [Legs — Custom Bipedal Robot](https://github.com/NateDixon47/Legs)

Legs is an independently designed, fabricated, and programmed 6-DoF bipedal robot exploring model-based and learning-based approaches to legged locomotion. The project spans mechanical design, actuator integration, robot dynamics, motion planning, state estimation, and real-time control, with an emphasis on transferring locomotion capabilities from simulation to physical hardware.

<p align="center">
  <img src="https://raw.githubusercontent.com/NateDixon47/Legs/main/docs/media/legs_picture.png" height="300">
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/NateDixon47/Legs/main/docs/media/constant_speed.gif" height="300">
  <br>
  <em>Assembled physical robot and model-based locomotion in MuJoCo.</em>
</p>

**Technical Highlights**

- Optimization-based whole-body control using quadratic programming.
- LIPM capture-point footstep planning and task-space trajectory generation.
- PPO-based locomotion policy trained in NVIDIA Isaac Lab.
- Custom mechanical design, quasi-direct-drive actuator integration, and CAN communication.
- Physical hardware validation and actuator system identification.

**Key Results**

| Metric | Result |
|---|---:|
| Simulated walking speed | Up to 1.6 m/s |
| Frontal disturbance rejection (simulation) | 80 N for 100 ms |
| Whole-body QP solve time | ~73 µs |
| Physical single-leg tracking error (position mode) | 1.4 mm RMS |
| Physical single-leg control rate | 200 Hz |

**Technologies:** C++, Python, ROS 2, MuJoCo, Isaac Lab, Eigen, OSQP, PyTorch, SolidWorks

[Explore the project, demonstrations, and technical implementation →](https://github.com/NateDixon47/Legs)

## Other Projects

| Project | Description |
|---|---|
| Automated Robotic Waste Sorting | Deep learning-based perception and autonomous robotic manipulation |
| Drone Object Detection and Depth Estimation | Aerial perception using YOLO and vision transformers |
| Motion Planning and Obstacle Avoidance | Autonomous navigation using global and local motion planning |
| Robot Dynamics and Actuator Analysis | Dynamic modeling and actuator load analysis |

## Technical Interests

- Legged and Humanoid Robotics
- Optimal Control and Model Predictive Control
- Whole-Body Control
- Reinforcement Learning
- Robot Dynamics and State Estimation
- Robotic Manipulation
- Robotics Hardware and Software Integration

## Technical Skills

**Programming:** C++, Python, MATLAB

**Robotics and Simulation:** ROS 2, ros2_control, MuJoCo, Isaac Sim, Isaac Lab, Gazebo

**Controls and Machine Learning:** Eigen, OSQP, PyTorch, OpenCV

**Hardware and Mechanical Design:** SolidWorks, CAN communication, actuator integration, embedded computing, rapid prototyping
