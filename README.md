# Edge-AI Powered Predictive Maintenance System

An embedded intelligence system that performs real-time anomaly detection on mechanical systems by analyzing vibration data locally on a microcontroller using TinyML. The system eliminates reliance on continuous cloud connectivity by enabling on-device intelligence.

---

## 🚀 Overview

This project demonstrates how machine learning models can be deployed on resource-constrained embedded systems (ESP32) to perform predictive maintenance through real-time anomaly detection.

---

## 🏗️ System Architecture

- Sensor (MPU6050) captures vibration data from a motor
- Data processed locally on ESP32 microcontroller
- TinyML model performs real-time anomaly detection
- System triggers local alerts upon detecting abnormal patterns

📌 *(Add diagram in `/hardware` folder)*

---

## ⚙️ Key Features

- 🧠 **On-device Machine Learning (TinyML)**  
- ⚡ **Real-time anomaly detection on ESP32**  
- 📡 **No dependency on cloud connectivity**  
- 🔋 **Optimized for low-power embedded systems**  
- 🔍 **Detection of faults like bearing failure and imbalance**

---

## 🛠️ Tech Stack

- **Hardware:** ESP32, MPU6050 (vibration sensor)  
- **ML:** TinyML, TensorFlow Lite  
- **Programming:** Embedded C / Arduino  
- **Data Processing:** Python (model training)  

---

## 🔬 Implementation Details

- Collected vibration data under normal operating conditions  
- Trained a lightweight anomaly detection model  
- Converted model to TensorFlow Lite format for deployment  
- Deployed model on ESP32 for continuous real-time inference  
- Implemented threshold-based anomaly detection logic  

---

## 📊 Key Outcomes

- Enabled real-time fault detection directly on embedded hardware  
- Eliminated latency and cloud dependency  
- Demonstrated feasibility of AI on resource-constrained devices  
- Improved reliability of predictive maintenance systems  

---

## ▶️ How It Works

1. Sensor captures vibration data  
2. Data is processed locally on ESP32  
3. TinyML model evaluates incoming data  
4. If anomaly detected → alert triggered  

---

## 📁 Project Structure

- `/hardware` → Circuit and setup  
- `/model` → Training and model files  
- `/firmware` → ESP32 implementation  
- `/data` → Sample datasets  

---

## 🎯 Future Improvements

- Multi-sensor fusion for improved accuracy  
- Integration with cloud dashboards  
- Advanced ML models for multi-class fault detection  

---

