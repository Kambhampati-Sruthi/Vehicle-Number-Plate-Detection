# 🚗 Vehicle Number Plate Detection and Recognition System

## 📖 Overview

The **Vehicle Number Plate Detection and Recognition System** is an AI-powered application that automatically detects vehicle number plates from images and extracts the corresponding registration numbers. The system utilizes **YOLOv8** for accurate number plate detection and **EasyOCR** for Optical Character Recognition (OCR).

This project aims to automate vehicle identification processes and can be used in applications such as parking management, toll collection, traffic monitoring, access control systems, and security surveillance.

---

## 🎯 Objectives

- Detect vehicle number plates from uploaded images.
- Extract registration numbers using OCR.
- Improve OCR accuracy through text cleaning and correction.
- Store recognized vehicle numbers for future reference.
- Provide a user-friendly web interface for interaction.

---

## ✨ Features

### 🔍 Vehicle Number Plate Detection
- Detects vehicle number plates using the YOLOv8 object detection model.
- Provides accurate localization of number plates.
- Supports images containing vehicles with visible registration plates.

### 📝 OCR-Based Text Recognition
- Extracts text from detected number plates using EasyOCR.
- Recognizes alphanumeric vehicle registration numbers.
- Works with different plate formats and styles.

### 🛠 OCR Error Correction
- Cleans OCR output by removing unwanted characters.
- Corrects common OCR recognition errors.
- Enhances overall recognition accuracy.

### 📊 CSV Logging
- Stores recognized vehicle numbers automatically.
- Maintains records for future analysis and tracking.
- Easy data management using CSV files.

### 🌐 Flask Web Interface
- Upload vehicle images through a browser.
- View detection and recognition results instantly.
- Simple and interactive user interface.

---

## 🏗️ System Architecture

```text
Input Image
      │
      ▼
YOLOv8 Number Plate Detection
      │
      ▼
Crop Detected Plate Region
      │
      ▼
EasyOCR Text Recognition
      │
      ▼
OCR Error Correction
      │
      ▼
Store Results in CSV
      │
      ▼
Display Output in Flask Web Interface
```

---

## 🧰 Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Core Programming Language |
| YOLOv8 | Number Plate Detection |
| EasyOCR | Optical Character Recognition |
| OpenCV | Image Processing |
| Flask | Web Application Framework |
| Pandas | Data Handling and CSV Logging |
| NumPy | Numerical Operations |

---

## 📁 Project Structure

```text
Vehicle-Number-Plate-Detection/
│
├── flask_app/
│   ├── app.py
│   ├── templates/
│   │   └── index.html
│   ├── static/
│   └── uploads/
│
├── models/
│   └── best.pt
│
├── logs/
│   └── vehicle_data.csv
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Kambhampati-Sruthi/Vehicle-Number-Plate-Detection.git

cd Vehicle-Number-Plate-Detection
```

### 2️⃣ Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Navigate to the Flask application directory:

```bash
cd flask_app
```

Run the Flask server:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## 🔄 Working Process

### Step 1: Upload Vehicle Image
The user uploads an image containing a vehicle.

### Step 2: Number Plate Detection
YOLOv8 detects the location of the number plate.

### Step 3: Plate Extraction
The detected plate region is cropped from the image.

### Step 4: OCR Recognition
EasyOCR extracts the registration number from the cropped plate.

### Step 5: Error Correction
The recognized text is cleaned and corrected.

### Step 6: Store Results
The extracted vehicle number is saved in a CSV file.

### Step 7: Display Output
The final result is displayed on the Flask web interface.

---

## 📊 Example Output

### Input
Vehicle image containing a visible number plate.

### Detected Plate

```text
Bounding Box Around Number Plate
```

### OCR Result

```text
AP39AB1234
```

### CSV Record

```csv
Vehicle_Number,Date,Time
AP39AB1234,2026-06-25,14:30:22
```

---

## 💡 Applications

- Smart Parking Systems
- Toll Collection Automation
- Traffic Monitoring
- Vehicle Access Control
- Campus Security Systems
- Law Enforcement Assistance
- Vehicle Entry and Exit Tracking

---

## 🚀 Future Enhancements

- Real-time video stream processing.
- CCTV camera integration.
- Vehicle tracking and counting.
- Database integration (MySQL/MongoDB).
- Multi-language number plate support.
- Cloud deployment.
- Analytics dashboard for monitoring.

---

## 📈 Advantages

- Fast and accurate number plate detection.
- Automated vehicle identification.
- Reduced manual effort.
- Easy-to-use web interface.
- Scalable and customizable solution.

---

## 📋 Requirements

```text
Python 3.9+
Flask
OpenCV
Ultralytics
EasyOCR
NumPy
Pandas
Torch
Torchvision
```

Install manually:

```bash
pip install flask ultralytics easyocr opencv-python pandas numpy torch torchvision
```

---

