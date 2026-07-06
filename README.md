# MediBot-7X Surgical Arm IK Simulation

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Three.js-black?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</div>

## Problem Statement
The planning, training, and execution of robotic-assisted surgeries require a deep understanding of complex robotic kinematics. Without effective visualization tools, it is difficult for medical professionals and engineers to verify how a robotic arm (with multiple degrees of freedom) will approach and interact with the patient during delicate procedures like a Hepatic Resection.

## Solution
The MediBot-7X Simulation is a web-based, 3D visualization tool that simulates a 7-Degree-of-Freedom (7-DOF) surgical robotic arm. Utilizing a Cyclic Coordinate Descent (CCD) Inverse Kinematics (IK) algorithm, it realistically demonstrates how the robotic arm physically moves to reach targeted surgical sites on a patient. It provides an immersive interface that includes live procedure steps, joint state monitoring, and simulated patient vitals.

## Architecture
- **Rendering Engine**: Three.js (WebGL) for real-time 3D graphics in the browser.
- **Kinematics Solver**: Custom JavaScript implementation of Forward Kinematics (FK) and CCD Inverse Kinematics (IK) to calculate joint angles for reaching 3D spatial targets.
- **UI & State Management**: Vanilla HTML/CSS/JavaScript driving a dynamic, medical-themed dashboard that tracks simulation phases, patient vitals, and arm telemetry.
- **Deployment**: Client-side single-page application (SPA), running entirely in the browser with no backend dependencies.

## Key Features
- **7-DOF CCD IK Solver**: Real-time calculation of complex joint angles allowing the arm to reach precise surgical coordinates.
- **Procedural Simulation**: Automated progression through 20 distinct surgical phases of a Laparoscopic Hepatic Resection (e.g., Trocar placement, Dissection, Resection, Closure).
- **Immersive 3D Environment**: Detailed surgical setup including an operating table, draped patient, medical equipment, and an articulated robotic arm.
- **Live Telemetry & Vitals**: Real-time dashboard displaying joint angles, End-Effector (EE) position/orientation, simulated force/torque (F/T) data, and a dynamic ECG monitor.
- **Interactive Controls**: Play, pause, reset, adjust simulation speed, and cycle through multiple camera viewing angles (Overview, Surgical Close-up, Overhead, Side).

## Folder Structure
```text
.
├── surgical_robot.html     # Main simulation application (HTML, CSS, Three.js, and Logic)
├── README.md               # Project documentation
├── requirements.txt        # Dependency information
└── setup_guide.md          # Setup and running instructions
```
