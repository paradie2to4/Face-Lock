# Face Locking Feature

A **face recognition system with advanced face locking capabilities** built with OpenCV, MediaPipe, and ArcFace ONNX. This project extends traditional face recognition with continuous tracking and action detection.

## 📌 Project Overview

This project implements a **complete face locking pipeline**:

1. Capture frames from a camera
2. Detect faces using Haar cascades
3. Extract 5 facial landmarks using MediaPipe
4. Align faces to canonical pose (112×112)
5. Extract 512‑D ArcFace embeddings
6. Enroll and recognize faces
7. **NEW**: Lock onto specific faces and track their actions

## 🎯 Face Locking Features

### Core Functionality
- **Manual Face Selection**: Choose which enrolled identity to lock (keys 1-9)
- **Stable Tracking**: System stays locked even during brief recognition failures
- **Action Detection**: Detects movement (left/right), blinks, and smiles
- **History Recording**: Saves timeline of actions to timestamped files

### Action Detection Capabilities
- **Movement Detection**: Face moved left/right (threshold: 15 pixels)
- **Blink Detection**: Eye aspect ratio changes (simple but effective)
- **Smile Detection**: Mouth width analysis (empirical threshold)

### Lock Behavior
- Lock timeout: 3 seconds after face disappears
- Visual indicator: Yellow border for locked face
- Ignores other faces while locked
- Maintains tracking through movement

---

## 🎯 Learning Objectives

By completing this project, you will understand:

- How **embedding-based face recognition** works
- Why **face alignment** is critical for accuracy
- How **ArcFace embeddings** represent identity
- How similarity thresholds control FAR and FRR
- How to debug a **multi-stage computer vision pipeline**

---

## 🗂️ Project Structure

```
Face-Locking/
│
├── src/
│   ├── camera.py          # Camera capture utility
│   ├── detect.py          # Face detection
│   ├── haar_5pt.py        # Haar + MediaPipe 5-point landmark detector
│   ├── align.py           # Face alignment logic
│   ├── embed.py           # ArcFace embedding extraction
│   ├── enroll.py          # Identity enrollment
│   ├── evaluate.py        # Threshold evaluation
│   ├── recognize.py       # Live face recognition
│   ├── face_lock.py       # 🆕 Face locking with action detection
│   └── face_lock_test.py  # 🆕 Camera-less testing
│
├── models/
│   └── embedder_arcface.onnx  # ArcFace ONNX model
│
├── data/
│   ├── enroll/            # Stored face embeddings
│   ├── db/                # Face database files
│   └── history/           # 🆕 Face locking action history
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Requirements

- **Python**: 3.9 or 3.10 (recommended)
- **OS**: Windows / Linux / macOS
- **Camera**: Webcam or USB camera

### Python Dependencies

Key libraries used:

- `opencv-python`
- `mediapipe==0.10.9`
- `numpy`
- `onnxruntime`

Install all dependencies:

```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run the Project

Make sure your virtual environment is activated before running commands.

### 1️⃣ Camera Test

```bash
python -m src.camera
```

✔ Confirms camera access

---

### 2️⃣ Face Detection

```bash
python -m src.detect
```

✔ Verifies face detection works

---

### 3️⃣ Landmark Detection (5‑Point)

```bash
python -m src.landmarks
```

✔ Confirms facial landmarks are detected

---

### 4️⃣ Face Alignment

```bash
python -m src.align
```

✔ Shows aligned 112×112 face output

---

### 5️⃣ Enrollment

Enroll a new identity:

```bash
python -m src.enroll
```

- Enter a person name
- Capture multiple samples
- Embeddings are saved to disk

---

### 6️⃣ Threshold Evaluation

```bash
python -m src.evaluate
```

✔ Computes genuine vs impostor distances
✔ Suggests an optimal threshold

---

### 7️⃣ Live Face Recognition

```bash
python -m src.recognize
```

✔ Displays recognized names or `Unknown`

---

### 8️⃣ Face Locking Feature

```bash
python -m src.face_lock
```

**Face Locking** extends recognition with continuous tracking and action detection:

**Features:**
- **Manual Face Selection**: Press 1-9 to lock onto a specific enrolled identity
- **Stable Tracking**: System stays locked even during brief recognition failures
- **Action Detection**: Detects movement (left/right), blinks, and smiles
- **History Recording**: Saves timeline of actions to timestamped files

**Controls:**
- `1-9`: Lock to detected face by number
- `c`: Clear current lock
- `r`: Reload face database
- `+/-`: Adjust recognition threshold
- `d`: Toggle debug overlay
- `q`: Quit

**Action Detection:**
- **Movement**: Face moved left/right (threshold: 15 pixels)
- **Blink**: Eye aspect ratio changes (simple detection)
- **Smile**: Mouth width analysis (empirical threshold)

**History Files:**
- Location: `data/history/`
- Format: `<face>_history_<timestamp>.txt`
- Example: `gabi_history_20260129112099.txt`
- Contains: Timestamp, action type, description

**Lock Behavior:**
- Lock timeout: 3 seconds after face disappears
- Visual indicator: Yellow border for locked face
- Ignores other faces while locked
- Maintains tracking through movement

---

## 🧠 How Face Recognition Works (Concept)

Instead of predicting labels, the system:

1. Converts faces into **512‑D embeddings**
2. Compares embeddings using **cosine / L2 distance**
3. Uses a **threshold** to decide identity

```
Same person → small distance
Different people → large distance
```

---

## 📏 Thresholds, FAR, and FRR

- **FAR (False Accept Rate)**: Stranger accepted as known
- **FRR (False Reject Rate)**: Known person rejected

Choosing a threshold is a **trade‑off**:

- Lower threshold → secure but strict
- Higher threshold → flexible but risky

---

## ⚠️ Common Issues & Fixes

### MediaPipe Error

```
AttributeError: module 'mediapipe' has no attribute 'solutions'
```

Fix:
```bash
pip uninstall mediapipe -y
pip install mediapipe==0.10.9
```

---

### Camera Not Opening

- Ensure no other app is using the camera
- Try changing camera index in code (`0 → 1`)

---
### Prepared by : SHAMI Paradie Emmanuella

