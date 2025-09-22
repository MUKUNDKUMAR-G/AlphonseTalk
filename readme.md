# AlphonseTalk

> *Real-Time Sign Language Detection & Speech Device*

![alt text](banner.png)

![GitHub Repo stars](https://img.shields.io/github/stars/MUKUNDKUMAR-G/AlphonseTalk?style=social)
![Python](https://img.shields.io/badge/Python-3.8-blue?logo=python\&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green?logo=opencv)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi-red?logo=raspberry-pi)

---

## 📑 Table of Contents

* [📌 Overview](#-overview)
* [🚀 Features](#-features)
* [🛠️ Tech Stack](#️-tech-stack)
* [📂 Project Structure](#-project-structure)
* [🖼️ Architecture](#-architecture)
* [🤟 Supported Gestures](#-supported-gestures)
* [⚙️ Installation & Setup](#️-installation--setup)
* [📊 Results](#-results)
* [🔮 Roadmap](#-roadmap)
* [🤝 Contributing](#-contributing)
* [👨‍💻 Authors](#-authors)

---

## 📌 Overview

**AlphonseTalk** is a **low-cost, portable, real-time AI device** that translates **American Sign Language (ASL)** gestures into **audible speech**.

Built with **Raspberry Pi 4**, **Computer Vision**, and **Deep Learning**, it enables inclusive communication for the **hearing & speech-impaired community**.

> 🎯 *Mission:* Break communication barriers with affordable assistive technology.

---

## 🚀 Features

- ✅ Detects **15+ ASL gestures** in real-time
- ✅ **Offline-first** – no internet dependency
- ✅ **<1 second latency** from gesture to speech
- ✅ Works on **edge devices** (Raspberry Pi, no GPU needed)
- ✅ **Portable design** powered by a power bank
- ✅ Open-source & expandable vocabulary

---

## 🛠️ Tech Stack

### 🔧 Hardware

* Raspberry Pi 4 (4GB RAM)
* 5MP Pi Camera
* TG113 Bluetooth Speaker
* Cooling Fan
* Power Bank (5000mAh)
* Sunboard Enclosure

### 💻 Software & Libraries

* Python 3.9
* OpenCV + CVZone + MediaPipe (gesture tracking)
* TensorFlow Lite (gesture classification)
* pyttsx3 (offline text-to-speech)
* Raspbian / BullyEyes OS

---

## 📂 Project Structure

```bash
ALPHONSETALK/
│── Data/                  # Gesture dataset
│   ├── Hello/
│   ├── Yes/
│   ├── No/
│   └── ...
│
│── Model/
│   ├── keras_model.h5     # Trained CNN model
│   ├── labels.txt         # Class labels
│   ├── data_Collection.py # Script for dataset generation
│   └── predict.py         # Main script (real-time detection + speech)
│
│── Hardware/              # Circuit diagrams & design
│── README.md              # Documentation
```

---

## 🖼️ Architecture

### 🔹 System Workflow

```
Gesture → Pi Camera → Preprocessing (OpenCV/MediaPipe)
       → CNN Model (TensorFlow) → Text Mapping
       → pyttsx3 (TTS Engine) → Bluetooth Speaker (TG113)
```

### 🔹 Data Flow Diagram (DFD)

![DFD](image.png)

### 🔹 Circuit Connectivity
![alt text](image-1.png)

---

## 🤟 Supported Gestures

| Gesture       | Output Speech      |
| ------------- | ------------------ |
| 👋 Hello      | "Hello"            |
| 👍 Yes        | "Yes"              |
| ✋ No          | "No"               |
| 🙏 Thanks     | "Thank You"        |
| 🤟 I Love You | "I Love You"       |
| 🍽️ Eat       | "I want to eat"    |
| 😢 Sad        | "I am feeling sad" |
| 😀 Happy      | "I am happy"       |
| 🆘 Help       | "I need help"      |
| ⏳ Wait        | "Please wait"      |
| ✋ Stop        | "Stop"             |
| ✌️ Peace      | "Peace"            |
| 🙇 Sorry      | "I am sorry"       |
| 🏠 Home       | "Let’s go home"    |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/MUKUNDKUMAR-G/AlphonseTalk.git
cd AlphonseTalk
```

### 2️⃣ Install Dependencies

```bash
pip install opencv-python==4.12.0.88 mediapipe==0.10.9 tensorflow==2.13.0 pyttsx3==2.99 cvzone==1.6.1
```

### 3️⃣ Run Gesture Collection (optional)

```bash
python Model/data_Collection.py
```

### 4️⃣ Start Real-Time Prediction

```bash
python Model/predict.py
```

---


## 📊 Results

* 🎯 **Accuracy:** \~80–85%
* ⚡ **Latency:** 0.5–1 sec
* 🔋 **Battery Life:** 2+ hours continuous use
* 📈 Tested across different lighting conditions

---

## 🔮 Roadmap

* [ ] Add **dynamic sign recognition** (continuous movements)
* [ ] Support **two-hand signs**
* [ ] Multilingual voice output 🌍
* [ ] **Speech-to-Sign** reverse mode
* [ ] Mobile companion app 📱
* [ ] Expand vocabulary to **100+ gestures**

---

## 🤝 Contributing

Contributions are welcome! 🚀

1. Fork the repo
2. Create a feature branch (`git checkout -b feature-name`)
3. Commit changes (`git commit -m "Added feature"`)
4. Push (`git push origin feature-name`)
5. Open a Pull Request

---
## 👨‍💻 Authors

<table>
  <tr>
    <td align="center"><a href="https://github.com/MUKUNDKUMAR-G"><img src="https://avatars.githubusercontent.com/u/160922957?v=4" width="100px;" alt="Mukundkumar G"/><br /><sub><b>Mukundkumar G</b></sub></a><br />Developer</td>
    <td align="center"><a href="https://github.com/RahulHardy385"><img src="https://avatars.githubusercontent.com/u/192762419?v=4" width="100px;" alt="M Rahul"/><br /><sub><b>M Rahul</b></sub></a><br />Hardware engineer</td>
    <td align="center"><a href="#"><img src="https://via.placeholder.com/100" width="100px;" alt="Kiran R"/><br /><sub><b>Kiran R</b></sub></a><br />Designer</td>
  </tr>
</table>


✨ *AlphonseTalk makes communication more inclusive, accessible, and affordable for the differently-abled community.*
