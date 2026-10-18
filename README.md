# Recycling Robot

![Python](https://img.shields.io/badge/Python-3.9-blue)
![MicroPython](https://img.shields.io/badge/MicroPython-1.19.1-orange)
![Pybricks](https://img.shields.io/badge/Pybricks-Latest-green)
![License](https://img.shields.io/badge/License-MIT-green)
![LEGO Mindstorms](https://img.shields.io/badge/LEGO%20Mindstorms-EV3-lightgrey)

### Recycling powered by robotics and AI: Sort smarter, for a cleaner future.

---

## Executive Summary

The **Recycling Robot** automates material sorting (plastic, metal, and paper) using LEGO Mindstorms EV3 hardware, MicroPython, and Pybricks. By harnessing sensor data (color, ultrasonic distance, and physical properties) and robust calibration, this project enhances the speed and accuracy of recycling processes while prioritizing safety and reproducibility.

---

## Key Features

- **Material Distinction**: Combines color, distance, and physical response measurements to reliably classify plastics, metals, and paper.
- **Robust Calibration Profiles**: Captures sensor readings, battery conditions, and environmental parameters for reproducible experimentation.
- **Safety-First Design**: Includes emergency-stop handling, motor current thresholds, and recovery mechanisms for jams and stalls.
- **Hardware Abstraction Layer**: Clear separation between hardware (sensor/motor I/O) and software logic for maintainability.
- **Simulation Interface**: Shared contract tests ensure consistent behavior across simulated and physical hardware adapters.
- **Benchmark Dataset**: Published labeled sensor datasets and reproducible testing protocols validate classification accuracy.
- **Versioned Artifacts**: Tracks calibration profiles and datasets to ensure traceability across hardware/software iterations.

---

## Architecture & Workflow

The Recycling Robot employs a state-driven robotic architecture, combining sensors, motors, and logic to sort detected items. The workflow integrates robust control mechanisms for safety, calibration, and fallback states. Below is a high-level flowchart:

```mermaid
flowchart TD
    A["Start (System Initialization)"] -->|"Load configuration and calibration profiles"| B["Idle State (Awaiting Item)"]
    B -->|"Detect with sensors (color, ultrasonic)"| C["Sensing State"]
    C -->|"Classify material type using thresholds"| D["Classification State"]
    D -->|"Plastic detected"| E["Plastic Bin"]
    D -->|"Metal detected"| F["Metal Bin"]
    D -->|"Paper detected"| G["Paper Bin"]
    E -->|"Move item using EV3 motor"| H["Return to Idle"]
    F -->|"Move item using EV3 motor"| H
    G -->|"Move item using EV3 motor"| H
    H -->|"Await next item or timeout"| B
    C -->|"Sensor error or stall"| X["Emergency Stop and Recover State"]
    X -->|"Retry or fail-safe mechanism"| H
```

--- 

## Tech Stack & Tools Breakdown

- **Programming Languages**: Python 3.9, MicroPython 1.19.1 (lightweight Python for EV3 robotics).
- **Frameworks**: Pybricks API (control of LEGO EV3 hardware).
- **Hardware**: 
  - LEGO Mindstorms EV3 (brick, motors).
  - Color and Ultrasonic Sensors for material detection.
- **Simulation Tools**: Python testing frameworks with interface contracts for hardware and simulators.
- **Version Control**: Git, with traceable calibration profiles and test datasets.

---

## Quickstart / Installation

Follow the steps below to configure and run the Recycling Robot on your LEGO EV3.

### Clone Repository
```bash
git clone https://github.com/EF361/recycling_robot.git
cd recycling_robot
```

### Install Dependencies
Ensure you have the required Python libraries and Pybricks environment:
```bash
pip install -r requirements.txt
```

### Deploy to LEGO EV3
Flash the MicroPython runtime and deploy the codebase:
```bash
pybricksdev upload --target=/dev/tty.EV3Brick recycling_robot.py
```

### Run Simulation (Optional)
Test the behavior using simulation tools:
```bash
python simulation/mock_robot.py
```

### Generate Benchmark Dataset
Run the calibration and data collection process:
```bash
python tools/calibration.py --output datasets/benchmark.csv
```

---

## How It Works: Material Classification Methodology

1. **Plastic**: Identified by high color saturation, light weight, and standard reflection distance. Confirmed by ultrasonic validation.
2. **Metal**: Recognized through unique reflectivity under the color sensor and distinct ultrasonic distance feedback.
3. **Paper**: Distinguished by surface texture responses (color-contrast patterns) and softer reflection measures.
4. **Dynamic Calibration**: Thresholds for classification are recalibrated periodically based on battery levels, environmental conditions, and sensor wear.

---

## Safety Features Specification

1. **Emergency Stop**: Automatically halts all motors when sensor errors or physical jams are detected.
2. **Current Monitoring**: Monitors motor current to prevent overheating or stalls.
3. **Retry Limits**: Handles failed sorting attempts gracefully, with configurable retries and fallback behavior.
4. **Safe Recovery States**: Resets to a stable idle state after error recovery.

---

## Benchmark Dataset

A labeled dataset containing sensor readings (color, ultrasonic distance, classification labels) is included under `datasets/benchmark.csv`. Accuracy claims use statistical evaluation against this dataset, detailed in `docs/metrics.md`.

For detailed accuracy testing methods, see:
```bash
cat docs/metrics.md
```

---

## Contributing

We welcome contributions! Please read the [CONTRIBUTING.md](CONTRIBUTING.md) file for coding standards, testing instructions, and feature proposals.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.

---

## Author

**Alicia Goh** (GitHub: EF361)  
A passionate AI and Software Engineer dedicated to advancing responsible robotics for a sustainable future.  
Connect on [LinkedIn](https://www.linkedin.com/in/EF361).