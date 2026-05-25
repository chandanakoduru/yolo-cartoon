# 🎨 Autonomous Robot for Real-Time Cartoonification

An AI-powered autonomous vision system that combines **YOLOv8 object detection** with advanced **image processing algorithms** to transform real-world objects into cartoon-style artwork in real time using a webcam feed.

---

## 📌 Overview

This project captures live video input, detects objects automatically, and applies a multi-stage cartoonification pipeline to generate artistic cartoon-style outputs. The system intelligently prioritizes detected objects using mathematical scoring methods and evaluates the quality of generated cartoon images using custom accuracy metrics.

The project demonstrates the practical application of:
- Computer Vision
- Machine Learning
- Mathematical Image Processing
- Real-Time Video Analysis

---

## 🚀 Key Features

### 🔍 Intelligent Object Detection
- Uses YOLOv8 Nano model for fast real-time object detection
- Detects multiple object categories including:
  - Humans
  - Animals
  - Electronics
  - Everyday objects

### 🧠 Smart Object Selection
Detected objects are ranked using:
- Detection confidence
- Object area
- Distance from image center
- Temporal stability across frames

This improves consistency and avoids unstable object switching.

### 🎨 Cartoonification Engine
The system converts real images into cartoon-style visuals using:
- Bilateral Filtering
- Adaptive Thresholding
- Edge Enhancement
- K-Means Color Quantization
- Morphological Noise Removal

### 🎛️ Real-Time Parameter Tuning
Interactive GUI sliders allow users to:
- Adjust edge sensitivity
- Modify smoothing strength
- Tune color quantization levels
- Experiment with cartoon presets live

### 📊 Quality Evaluation Metrics
The generated cartoon images are evaluated using custom mathematical metrics such as:
- Texture Reduction
- Edge Preservation
- Region Flatness
- Color Simplification
- Structural Integrity

---

## 🧮 Mathematical Concepts Implemented

| Mathematical Technique | Application |
|------------------------|-------------|
| K-Means Clustering | Color quantization |
| Bilateral Filtering | Edge-preserving smoothing |
| Adaptive Thresholding | Cartoon edge generation |
| Canny Edge Detection | Edge extraction |
| Morphological Operations | Noise removal |
| Laplacian Variance | Texture analysis |
| Weighted Scoring Formula | Object prioritization |
| HSV Color Manipulation | Saturation enhancement |

---

## 🛠️ Technologies Used

- Python
- OpenCV
- YOLOv8
- NumPy
- Scikit-learn
- Ultralytics
- Jupyter Notebook

---

## 📂 Project Modules

| File Name | Description |
|-----------|-------------|
| `robot_main.py` | Main autonomous robot system |
| `cartoon_filter.py` | Cartoonification pipeline |
| `tune_filter.py` | Real-time parameter tuning GUI |
| `test.py` | Static image cartoonification |
| `requirements.txt` | Python dependencies |

---

## ▶️ How to Run

### 1️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Run Main System

```bash
python robot_main.py
```

### 3️⃣ Tune Parameters

```bash
python tune_filter.py
```

---

## 🎯 Applications

- AI-based artistic image generation
- Smart surveillance visualization
- Educational computer vision projects
- Real-time multimedia processing
- Interactive AI systems

---

## 🔮 Future Enhancements

- GPU acceleration for faster processing
- Mobile application integration
- Additional cartoon art styles
- Face-specific stylization
- Cloud-based deployment

---

## 👩‍💻 Developed By

**Chandana Koduru**  
B.Tech CSE (Artificial Intelligence)

---

## 📜 License

This project was developed for educational and research purposes to demonstrate real-world applications of artificial intelligence, mathematics, and computer vision.
