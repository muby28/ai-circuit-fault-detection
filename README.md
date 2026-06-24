# AI-Based Fault Detection in Electronic Circuits

This repository contains the complete implementation of an intelligent diagnostic system designed to automatically detect, classify, and troubleshoot faults in electronic circuits using machine learning. It features a modern Streamlit telemetry dashboard, an integrated SQLite database for logging/diagnostics recommendations, and C++ Arduino firmware for ESP32 edge deployment.

---

## 1. IEEE-Style Abstract

**Abstract**—Modern electronic systems are growing increasingly complex, rendering traditional manual diagnostic methods slow, error-prone, and inefficient. This paper presents an end-to-end intelligent circuit diagnostic system that leverages machine learning (ML) models to automatically classify electrical circuit faults in real-time. By monitoring primary parameters—Voltage ($V$), Current ($I$), and Temperature ($T$)—and deriving secondary indicators—Resistance ($R$) and Power ($P$)—the system identifies critical states, including open circuits, short circuits, component degradation, power supply voltage deviations, and environmental thermal overloads. We compare four classifiers: Decision Tree, Support Vector Machine (SVM), Random Forest, and XGBoost. The Random Forest and XGBoost classifiers demonstrated outstanding diagnostic performance, achieving validation accuracies above $99.5\%$. Telemetry logging is handled via an integrated SQLite database, providing automated engineering resolution recommendations. Furthermore, a conceptual edge computing pipeline using an ESP32 microcontroller demonstrates the feasibility of real-time, low-latency deployment for industrial predictive maintenance. This system significantly mitigates circuit diagnosis time, minimizes human error, and facilitates transition toward proactive maintenance paradigms in electronic manufacturing and automotive sectors.

*Keywords—Electronic Fault Detection; Machine Learning; Telemetry; Streamlit; ESP32; Edge Computing; Predictive Maintenance.*

---

## 2. Project Summary (300 Words)

In the field of electronics engineering, ensuring the reliability of PCB assemblies and circuitry is paramount. Historically, fault isolation and troubleshooting have relied on manual inspection using digital multimeters, oscilloscopes, and functional test fixtures. This process is time-consuming, requires specialized expertise, and is largely reactive—occurring only after a complete system failure. 

To address these inefficiencies, this project introduces a software-defined, intelligent system for automatic circuit fault classification. The system operates by collecting sensor telemetry (voltage, current, temperature) and applying physical electrical laws (Ohm's Law, Joule heating) to compute circuit resistance and power consumption. We compile these parameters into a multi-class dataset containing six operational states: Normal Circuit, Open Circuit Fault, Short Circuit Fault, Component Failure (resistance drift), High Temperature Fault (overheating), and Power Supply Fault (surges/sags).

Four machine learning architectures (Decision Tree, SVM, Random Forest, and XGBoost) are trained and benchmarked. The models successfully learn to map the boundaries between electrical properties and specific failure modes, providing high-precision classifications with confidence metrics. 

A central Streamlit-based web dashboard provides engineers with a real-time diagnostic portal, complete with manual sliders, preset simulators, and automated repair instructions retrieved from a SQLite database. Additionally, bulk analytics features enable users to upload telemetry logs to perform batch checks, visualize correlations, and run predictive maintenance. 

Finally, to demonstrate real-world integration, the project includes an ESP32 C++ firmware module. The ESP32 is programmed to interface with physical sensor nodes (voltage dividers, current sensors, and thermistors), preprocess the telemetry on-chip, and upload the data via Wi-Fi. This bridge connects physical electronic hardware with central cloud AI models, outlining a clear path for industrial IoT and smart factory applications.

---

## 3. Resume Project Description

**Title: AI-Based Fault Detection in Electronic Circuits (IoT & Machine Learning)**
* **Role**: Lead Full-Stack & Embedded AI Engineer
* **Technologies**: Python, Streamlit, Scikit-learn, XGBoost, SQLite, C++ (ESP32 Arduino), Pandas, NumPy, Matplotlib, Seaborn.
* **Core Contributions**:
  * Designed and implemented a physics-based synthetic telemetry generator creating 5,000 samples modeling voltage, current, resistance, power, and thermal equations under various circuit faults.
  * Built, trained, and benchmarked four ML classifiers (Random Forest, XGBoost, Decision Tree, SVM). Achieved $>99.5\%$ classification accuracy using Random Forest/XGBoost.
  * Developed a modern Streamlit web dashboard for real-time manual testing, preset fault simulations, and batch telemetry CSV upload.
  * Designed an integrated SQLite database schema to store fault occurrences and map diagnostic rules to specific action items, automating troubleshooting guidance for technicians.
  * Authored modular C++ firmware for ESP32 edge deployment, demonstrating telemetry data acquisition from ACS712 current sensors and voltage dividers, and transmitting HTTP JSON payloads.

---

## 4. Problem Statement & AI Benefits

### Challenges in Manual Fault Detection
1. **Time-Consuming Diagnostics**: Technicians must manually probe various test points on a circuit board to isolate a fault, which takes hours for complex PCBs.
2. **Specialized Expertise Required**: Interpreting oscilloscopes and tracing schematic schematics requires highly skilled engineers.
3. **Reactive Nature**: Manual methods only detect problems *after* the circuit has failed, often leading to secondary component damage (e.g., a short resistor burning out a nearby IC).
4. **Human Error**: Probing the wrong trace can accidentally introduce short-circuits, destroying components.

### Why AI is Beneficial for Circuit Diagnosis
1. **Multi-Variable Analytics**: ML algorithms can simultaneously evaluate voltage, current, resistance, and temperature trends, detecting complex faults that are hard to identify individually.
2. **Instant Classification**: Inferences run in milliseconds, enabling instant automatic shutoff or warning triggers.
3. **Predictive Maintenance**: Algorithms can recognize early indicators of component degradation (such as slow thermal rise or resistance drift) before actual failure occurs.
4. **Automated Knowledge base**: Incorporating expert diagnostic recommendations in a central AI system ensures that troubleshooting procedures are standardized.

---

## 5. Folder Structure

```text
ai-circuit-fault-detection/
├── data/
│   └── circuit_fault_dataset.csv       # 5,000 sample physics-based telemetry CSV
├── models/
│   ├── best_model.joblib               # Serialized best model (Random Forest / XGBoost)
│   ├── scaler.joblib                   # Serialized StandardScaler
│   ├── label_encoder.joblib            # Serialized target string encoder
│   └── model_comparison.json           # Evaluation metrics (Accuracy, F1, Conf Matrix)
├── src/
│   ├── __init__.py
│   ├── data_generator.py               # Generates physics-based telemetry dataset
│   ├── model_trainer.py                # Preprocesses data, trains and compares ML models
│   ├── database.py                     # SQLite engine for logging & resolution steps
│   ├── dashboard.py                    # Streamlit interactive UI application
│   └── esp32_firmware.ino              # Arduino/C++ code for ESP32 edge node
├── requirements.txt                    # Python library requirements
├── INSTALL.md                          # Quick installation and run guide
└── README.md                           # Main documentation (this file)
```

---

## 6. Fault Class Definitions & Output Mapping

| Class / Output Label | Electrical Signature | Potential Cause | Severity |
| :--- | :--- | :--- | :--- |
| **Normal Circuit** | $V \approx 12\text{V}$, $I \approx 1\text{A}$, $R \approx 12\Omega$, $T \approx 35^\circ\text{C}$ | Normal operation. | Low |
| **Open Circuit Fault** | $I \approx 0\text{A}$, $R \ge 100\text{k}\Omega$, $T \approx \text{ambient}$ | Loose wires, cracked solder, blown fuse. | High |
| **Short Circuit Fault** | $V \approx \text{low}$, $I \ge 8\text{A}$, $R \le 0.3\Omega$, $T \ge 75^\circ\text{C}$ | Solder bridge, failed capacitor, track short. | Critical |
| **Component Failure** | $R$ drifts to abnormal bounds ($2-4\Omega$ or $25-60\Omega$) | Resistor aging, semiconductor degradation. | Medium |
| **High Temperature Fault** | $T \ge 80^\circ\text{C}$, other telemetry is normal | Environment heat, detached heatsink. | Critical |
| **Power Supply Fault** | $V \le 8\text{V}$ (sag) or $V \ge 15.5\text{V}$ (surge) | Unstable power adapter, bad regulator. | High |

---

## 7. Machine Learning Model Benchmarks

The system evaluates four main models:
1. **Decision Tree**: Simple, fast, and highly interpretable. Serves as a baseline.
2. **Random Forest**: An ensemble of decision trees. Exceptionally robust, reduces overfitting, and handles high non-linearity.
3. **SVM (Support Vector Machine)**: Draws optimal hyperplanes in high-dimensional scaled space. Great for clear margins of separation.
4. **XGBoost (Extreme Gradient Boosting)**: Modern gradient boosting classifier. Delivers state-of-the-art accuracy, optimized for speed.

The metrics are logged in `models/model_comparison.json`. During training, the pipeline automatically identifies the model with the highest F1-Score and saves it as `best_model.joblib`.

---

## 8. ESP32 Edge Deployment & Hardware Description

Deploying this project physically involves a hardware node (the ESP32) sending sensor readings to the Python backend.

### Hardware Components:
1. **ESP32 Dev Module**: Master microcontroller with built-in Wi-Fi and ADC converters.
2. **ACS712 Current Sensor**: Hall-effect sensor which outputs an analog voltage proportional to current ($185\text{mV}/\text{A}$ for the 5A module).
3. **Voltage Divider Circuit**: Two resistors (e.g., $10\text{k}\Omega$ and $2.2\text{k}\Omega$) scaling $12\text{V}$ down to $< 3.3\text{V}$ to safely feed into the ESP32 ADC pin.
4. **DS18B20 1-Wire Temperature Sensor**: High-resolution digital thermometer measuring component case temperature.
5. **RGB LED**: Local status indicator showing Green (Healthy), Orange (Warning), Red (Critical Fault).

### ESP32 Schematic / Connection Diagram (ADC Pins):
```text
  [ 12V Power Source ] ---> [ Current Sensor ACS712 ] ---> [ Load Circuit ]
           |                                                      |
           |---> [ Voltage Divider (10k / 2.2k) ]                 |
                        |                                         |
                        v                                         v
                 ESP32 GPIO 35 (ADC)                       ESP32 GPIO 34 (ADC)
                 
  [ DS18B20 Temp Sensor ] ---> ESP32 GPIO 4 (1-Wire digital bus)
  [ RGB Status LED ]       ---> ESP32 GPIO 18, 19, 21 (Digital output)
```

---

## 9. Future Enhancements

1. **Anomaly Detection (Unsupervised Learning)**: Train Autoencoders or Isolation Forests to identify unknown fault states not present in the initial training data.
2. **Time-Series Forecasting**: Leverage LSTMs or GRUs to predict component temperature and resistance trends minutes in advance, providing warning alerts.
3. **On-Chip Inference (TinyML)**: Use TensorFlow Lite for Microcontrollers to compile the trained Decision Tree or Random Forest directly onto the ESP32, enabling localized offline decision-making.
4. **MQTT and IoT Cloud Integration**: Route the ESP32 data through an MQTT broker (like Mosquitto) to AWS IoT Core or ThingsBoard for large-scale enterprise analytics.
