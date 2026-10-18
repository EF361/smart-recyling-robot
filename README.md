# Recycling Robot ⚙️♻️
[![Python](https://img.shields.io/badge/Python-3.10-blue)](https://www.python.org/)  
[![MicroPython](https://img.shields.io/badge/MicroPython-1.19.1-yellow)](https://micropython.org/)  
[![Pybricks](https://img.shields.io/badge/Pybricks-Compatible-brightgreen)](https://docs.pybricks.com/en/stable/)  
[![Platform](https://img.shields.io/badge/LEGO%20Mindstorms-EV3-orange)](https://education.lego.com/en-us/lego-education-mindstorms-ev3)  
[![License](https://img.shields.io/badge/License-MIT-informational)](./LICENSE)  

## 🚀 Executive Summary
**Recycling Robot** is an intelligent robotics project designed to automate material sorting for recycling purposes using the LEGO Mindstorms EV3 system. It leverages MicroPython, Pybricks, and advanced sensor-actuator workflows to perform efficient, accurate waste classification while prioritizing modularity, fail-safe design, and repeatable results.

## 🔑 Key Features
- **Material Classification**: Supports rule-based classifications via sensor thresholds, enabling detection of plastic, metal, paper, and other materials. Future updates may include model-driven classifications.
- **Reproducible Pipeline**: Clear calibration steps and deterministic bench tests ensure reliable operations across hardware revisions.
- **Fail-Safe Mechanisms**: Handles motor stalls, jams, sensor timeouts, low battery scenarios, and emergency stops gracefully.
- **Simulation-Ready**: Hardware I/O abstraction allows behavior to be tested using simulated sensors and actuators.
- **Modular Design**: Separation of control logic, state management, and hardware integration for maintainability and rapid iteration.
- **Performance Analysis**: Includes test protocols and accuracy metrics with labeled datasets for benchmarking.

---

## 🌐 Architecture & Workflow
The system integrates multiple components, including sensors for material detection, motors for physical sorting, and a state-driven logic controller. Below is a high-level workflow:

```mermaid
graph LR
A[Start] --> B[Sensor Initialization]
B --> C[Material Detection & Classification]
C --> D{Material Identified?}
D -- Yes --> E[Actuator Control & Sorting]
D -- No/Unknown Material --> F[Fail-Safe Handling]
E --> G[Update Logs & Metrics]
F --> G
G --> H[End]
```

### Wiring Diagram
| Component          | Port Number (EV3) | Description                      |
|--------------------|--------------------|----------------------------------|
| Color Sensor       | Port (1)          | Detects material color/shade     |
| Ultrasonic Sensor  | Port (2)          | Measures material proximity      |
| Motor A (Actuator) | Port (A)          | Drives sorting to bin 1          |
| Motor B (Actuator) | Port (B)          | Drives sorting to bin 2          |

---

## 🛠️ Tech Stack & Tools Breakdown
- **Python 3.10**: High-level scripting and algorithm development.
- **MicroPython 1.19.1**: Runs lightweight Python scripts on the EV3 hardware.
- **Pybricks API**: Interfaces with sensors and actuators on LEGO Mindstorms EV3.
- **LEGO Mindstorms EV3**: Scalable robotic hardware designed for educational and prototyping use.

---

## ⚡ Quickstart / Installation
Get started with the **Recycling Robot** in just a few steps:

1. **Clone Repository**:
   ```bash
   git clone https://github.com/username/recycling_robot.git
   cd recycling_robot
   ```

2. **Environment Preparation**: Ensure you have MicroPython 1.19.1 and Pybricks installed on your LEGO EV3 brick. Follow the [Pybricks installation guide](https://docs.pybricks.com/en/stable/installing.html).

3. **Load Code to EV3**:
   Upload the Python scripts to your EV3 brick via USB or Bluetooth. For example:
   ```bash
   pybricks-micropython recyling_robot/main.py
   ```

4. **Power On & Calibrate**:
   - Place test materials in front of sensors.
   - Adjust thresholds for each material type (if rule-based classification is used). A helper script (`/calibration/setup_calibration.py`) is included.

5. **Run the Robotics System**:
   Activate the system using:
   ```bash
   python main.py
   ```
   Monitor the logs for material detections and fail-safes.

---

## 🔍 Testing & Debugging
1. **Unit Testing**: Each module (sensors, motors, logic) is testable independently with mock hardware. A `tests/` directory contains mock examples.
2. **Deterministic Bench Testing**:
   - Bench test scripts include labeled datasets and known outputs.
   - Run the test process via:
     ```bash
     python tests/bench_test.py
     ```
3. **Accuracy Metrics**:
   - Test accuracy is logged for material classifications.
   - Sample metric: *“Plastic: 95% accuracy, Paper: 92% accuracy”* across 500 items.

---

## 🔒 Fail-Safe Behaviors
Here’s a summary of fail-safe mechanisms implemented:
- **Jams**: If an actuator is unable to complete movement, retry logic disengages and resolves the issue.
- **Sensor Timeout**: If sensors fail to respond, default actions (like halting the system) are performed.
- **Unknown Material**: Materials that don’t meet threshold criteria are logged and discarded safely.
- **Low Battery**: When battery levels dip, the system enters a low-power standby mode and alerts the operator.
- **Emergency Stop**: Physical or software-level emergency stop triggers immediate shutdown.

---

## 📚 Documentation & Compatibility Notes
- **Firmware**: MicroPython 1.19.1 has been tested. Compatibility with other firmware versions is not guaranteed.
- **Hardware Revision**: Confirm hardware revision of LEGO EV3 to ensure port mappings align with the documentation.
- **Future Compatibility**:
  - Plans for migrating classification to model-driven approaches.
  - Integrating advanced sensors (e.g., thermal, capacitive sensors).

---

## 📜 License
This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

---

## ✨ Contributions
We welcome contributions to enhance the **Recycling Robot**! Please open issues or submit pull requests to the repository. 

---

**Maintainer**: Alicia Goh | GitHub: [Alicia Goh (EF361)](https://github.com/EF361)