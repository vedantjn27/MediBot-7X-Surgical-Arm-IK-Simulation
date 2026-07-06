# Setup Guide for MediBot-7X Simulation

## Prerequisites
- A modern web browser (e.g., Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari).
- An active internet connection (required to load the Three.js library from the CDN).

## Installation
Since this is a client-side application, no installation or build processes are required.
1. Download or clone the repository to your local machine.
2. Navigate to the `MediBot-7X Surgical Arm IK Simulation` folder.

## Running the Simulation
1. Locate the `surgical_robot.html` file in the directory.
2. Open the file directly in your web browser. You can do this by:
   - Double-clicking the file.
   - Right-clicking the file and selecting "Open with..." and choosing your preferred browser.
   - Dragging and dropping the file into an open browser window.

## Usage Guide
Once the simulation is loaded in your browser, you can interact with it using the bottom control panel:
- **▶ START**: Begins the surgical procedure simulation. The arm will start moving to the initial patient targets.
- **⏸ PAUSE**: Pauses the current arm movement and procedure progression.
- **↺ RESET**: Stops the simulation and resets the arm, patient vitals, and procedure steps back to their initial states.
- **📷 CAM**: Cycles through different camera perspectives (Overview, Surgical Close-up, Overhead, Side Profile).
- **SPEED Slider**: Adjusts the speed multiplier of the simulation. Drag left to slow down the procedure, drag right to speed it up.
- **⚠ E-STOP**: Immediately halts all motion and triggers an emergency stop state.
