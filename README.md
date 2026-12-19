# AI Criminal Face Recognition System

A real-time **AI-powered Criminal Face Recognition & Surveillance System** built from scratch using a **custom Convolutional Neural Network (CNN)** (no pretrained models), **OpenCV Haar Cascade** face detection, **Flask** live video streaming, audio alarm alerts, and a modern **Light/Dark Mode Glassmorphism** web dashboard.

---

## Screenshots

| Dark Mode | Light Mode |
| :---: | :---: |
| ![Dark Mode Dashboard](Screenshot%202026-03-08%20201508.png) | ![Light Mode Dashboard](Screenshot%202026-03-08%20201525.png) |

---

## Features

- **Real-Time Face Detection:** Fast face localization using OpenCV Haar Cascade (`haarcascade_frontalface_default.xml`).
- **Custom CNN Classifier:** 3-block Convolutional Neural Network built with TensorFlow/Keras (128×128 RGB input, Conv2D + MaxPooling2D, Dense + Dropout, Softmax output).
- **Live Surveillance Web Dashboard (`templates/index.html`):**
  - Toggleable **Light Mode & Dark Mode** (saved in `localStorage`).
  - Compact glassmorphism layout designed to fit cleanly in a single window screen.
  - Live MJPEG webcam feed with animated scanning line overlay.
  - Real-time system status panel, blinking alert indicator, and live detection log with timestamps.
  - Activity overview counters for **Criminals Detected** and **Unknown Faces**.
- **Instant Audio Alarm:** Triggers `alarm.mpeg` in a background thread whenever a known criminal is detected above the confidence threshold (`0.80`).
- **Complete Training & Evaluation Pipeline:** Modular scripts for face detection check, dataset collection, preprocessing, model definition, training with data augmentation, evaluation (confusion matrix & classification report), and standalone OpenCV recognition.

---

## Model Results

| Training Accuracy | Confusion Matrix |
| :---: | :---: |
| ![Training Accuracy](results/accuracy_graph.png) | ![Confusion Matrix](results/confusion_matrix.png) |

---

## Project Structure

```text
Criminal_Face_Recognition/
├── app.py                              # Flask web server & live recognition stream
├── alarm.mpeg                          # Audio alert played on criminal detection
├── requirements.txt                    # Python dependencies
├── README.md                           # Project documentation
├── dataset/
│   └── raw/                            # Collected face images per class
│       ├── criminal_1/
│       ├── criminal_2/
│       └── unknown/
├── haarcascade/
│   └── haarcascade_frontalface_default.xml
├── models/
│   └── cnn_face_model.h5               # Trained custom CNN model
├── results/
│   ├── accuracy_graph.png              # Train vs. validation accuracy plot
│   └── confusion_matrix.png            # Evaluation confusion matrix
├── scripts/
│   ├── 01_face_detection.py            # Verify webcam & Haar Cascade face detection
│   ├── 02_dataset_collection.py        # Capture labeled face images via webcam
│   ├── 03_preprocessing.py             # Resize, normalize & export X.npy / y.npy
│   ├── _04_cnn_model.py                # Custom CNN architecture definition
│   ├── 05_train_model.py               # Train CNN with data augmentation
│   ├── 06_evaluate_model.py            # Evaluate model & save confusion matrix
│   └── 07_realtime_recognition.py      # Standalone OpenCV real-time recognizer
├── templates/
│   └── index.html                      # Modern Light/Dark Mode dashboard UI
└── manual of criminal app.pdf          # Project manual
```

---

## Tech Stack

- **Backend:** Python, Flask
- **Deep Learning:** TensorFlow, Keras (Custom CNN), NumPy, h5py
- **Computer Vision:** OpenCV (`opencv-python`), Pillow
- **Evaluation & Plots:** scikit-learn, Matplotlib, Seaborn
- **Frontend:** HTML5, CSS3 (Glassmorphism, CSS Variables), JavaScript, Bootstrap 5, Font Awesome, Google Fonts (*Outfit*)
- **Alerts:** `playsound`

---

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/rabishankar21/Criminal_Face_Recognition.git
cd Criminal_Face_Recognition
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

### Run the Web Dashboard (uses the trained model)

```bash
python app.py
```

Then open your browser and navigate to:
```
http://127.0.0.1:5000
```

### (Optional) Retrain the Model from Scratch

Run the pipeline scripts from the project root directory in order:

```bash
# 1. Test webcam face detection
python scripts/01_face_detection.py

# 2. Collect face images (edit `person_name` inside the script; press 's' to save, 'q' to quit)
python scripts/02_dataset_collection.py

# 3. Preprocess dataset (generates X.npy and y.npy)
python scripts/03_preprocessing.py

# 4. Inspect CNN architecture
python scripts/_04_cnn_model.py

# 5. Train the model (saves models/cnn_face_model.h5 & results/accuracy_graph.png)
python scripts/05_train_model.py

# 6. Evaluate the model (saves results/confusion_matrix.png)
python scripts/06_evaluate_model.py

# 7. Run standalone OpenCV real-time recognition (without web UI)
python scripts/07_realtime_recognition.py
```

> **Note:** Make sure the label mapping order in `app.py` and `scripts/07_realtime_recognition.py` matches the class folder order printed by `scripts/03_preprocessing.py`.

---

## API Endpoints

| Route | Method | Description |
| :--- | :---: | :--- |
| `/` | `GET` | Serves the live surveillance dashboard UI |
| `/video_feed` | `GET` | Streams annotated MJPEG video from the webcam |
| `/status` | `GET` | Returns the latest detected identity (`UNKNOWN`, `CRIMINAL 1`, `CRIMINAL 2`) |

---

## Disclaimer

This project is built strictly for **educational and demonstration purposes** using a custom CNN model. It is not intended for production law-enforcement deployment.
