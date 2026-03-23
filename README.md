# 😷 Face Mask Detection System

## 📌 Project Overview

This project is a **real-time Face Mask Detection System** that uses deep learning and computer vision techniques to detect whether a person is wearing a face mask or not through a webcam.

It combines **face detection (OpenCV DNN)** with a **deep learning classification model (MobileNetV2)** to provide accurate predictions in real time.

---

## 🚀 Features

* Real-time face detection using webcam
* Detects **Mask** and **No Mask**
* Displays bounding boxes with labels
* Fast and efficient using deep learning
* Easy to run and extend

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Libraries & Frameworks:**

  * TensorFlow / Keras
  * OpenCV
  * NumPy
  * Imutils
* **Model Used:**

  * MobileNetV2 (for mask classification)
  * Caffe-based SSD (for face detection)

---

## 📁 Project Structure

```
Face-Mask-Detection-master/
│
├── dataset/
│   ├── with_mask/
│   └── without_mask/
│
├── face_detector/
│   ├── deploy.prototxt
│   └── res10_300x300_ssd_iter_140000.caffemodel
│
├── mask_detector.h5
├── detect_mask.py   # Main file (your script)
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```
git clone https://github.com/your-username/your-repo-name.git
cd Face-Mask-Detection-master
```

### 2️⃣ Create Virtual Environment (Optional)

```
python -m venv .venv
source .venv/Scripts/activate   # Windows
```

### 3️⃣ Install Dependencies

```
pip install tensorflow opencv-python imutils numpy
```

---

## ▶️ How to Run

```
python detect_mask.py
```

👉 Make sure:

* Webcam is connected
* `mask_detector.h5` file is present

---

## 📊 Output

* Webcam window opens
* Faces are detected in real time
* Label shows:

  * 🟢 **Mask**
  * 🔴 **No Mask**

Press **'q'** to exit.

---

## 🧠 Working Principle

1. Capture video stream from webcam
2. Detect faces using OpenCV DNN model
3. Extract face region (ROI)
4. Preprocess image using MobileNetV2
5. Predict mask / no mask
6. Display result with bounding box

---

## ⚠️ Requirements

* Python 3.8+
* Webcam device
* Pre-trained model file (`mask_detector.h5`)

---

## 🔥 Future Improvements

* Add face recognition
* Deploy on web/mobile app
* Improve accuracy with custom dataset
* Add alert system (sound/notification)

---

## 👨‍💻 Author

Sanket Yewale

---

## 📜 License

This project is for educational purposes.
