# Installation and Setup Guide

Follow these instructions to install dependencies and run the **AI-Based Fault Detection in Electronic Circuits** system.

## Prerequisites

1. **Python**: Make sure Python 3.8 to 3.11 is installed. Check with:
   ```bash
   python --version
   ```
2. **Git** (Optional): To clone the repository.
3. **Arduino IDE**: (Optional) For compiling and flashing firmware to the ESP32.

---

## 🛠️ Step-by-Step Installation

### 1. Clone or Extract the Project
Open your terminal (PowerShell, Command Prompt, or Bash) and navigate to the project directory:
```bash
cd ai-circuit-fault-detection
```

### 2. Set Up a Virtual Environment (Recommended)
Create a Python virtual environment to isolate project packages:
```bash
python -m venv venv
```
Activate the virtual environment:
- **Windows (PowerShell)**:
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- **Windows (CMD)**:
  ```cmd
  .\venv\Scripts\activate.bat
  ```
- **Linux/macOS**:
  ```bash
  source venv/bin/activate
  ```

### 3. Install Dependencies
Install all required libraries using `pip`:
```bash
pip install -r requirements.txt
```

---

## 🚀 Execution Workflow

### Step 1: Generate the Circuit Telemetry Dataset
Run the data generator script to synthesize the electronics training dataset:
```bash
python src/data_generator.py
```
This generates the dataset file at `data/circuit_fault_dataset.csv`.

### Step 2: Train the Machine Learning Models
Train and compare the Random Forest, XGBoost, Decision Tree, and SVM classifiers:
```bash
python src/model_trainer.py
```
This will:
1. Print evaluation benchmarks for each model.
2. Select the best performing model.
3. Save the serialized model and preprocessing objects into the `models/` directory.

### Step 3: Run the Central Streamlit Dashboard
Launch the web interface for real-time analysis, batch classification, and performance telemetry:
```bash
streamlit run src/dashboard.py
```
The application will automatically launch in your default web browser at `http://localhost:8501`.

---

## 🔌 ESP32 Edge Deployment

To deploy the telemetry collection module to a physical ESP32 edge microcontroller:
1. Open the [esp32_firmware.ino](file:///src/esp32_firmware.ino) file in the **Arduino IDE**.
2. Configure your Wi-Fi credentials in the script:
   ```cpp
   const char* ssid = "YOUR_SSID";
   const char* password = "YOUR_PASSWORD";
   ```
3. Update the `serverUrl` variable with the IP address of your machine running the Streamlit app:
   ```cpp
   const char* serverUrl = "http://<YOUR_IP_ADDRESS>:8501/api/predict";
   ```
4. Install the ESP32 board support packages in Arduino IDE:
   - Go to `File > Preferences` and add `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json` to the Board Manager URLs.
   - Go to `Tools > Board > Boards Manager`, search for `esp32`, and install.
5. Connect your ESP32 via USB and upload the sketch!
