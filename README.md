# AI-Based Face Recognition Attendance System

## Overview

The AI-Based Face Recognition Attendance System is an automated attendance management solution that uses Computer Vision and Deep Learning to identify students in real time and record attendance accurately. The system eliminates manual attendance tracking, reduces proxy attendance, and improves efficiency through facial recognition technology.

## Features

* Real-time face detection and recognition
* Automated attendance logging
* Subject-wise attendance tracking
* Duplicate attendance prevention
* Unknown face detection
* Timestamp-based attendance records
* CSV-based data storage
* Scalable architecture for future database integration

## Technologies Used

* Python
* OpenCV
* NumPy
* face_recognition Library
* CNN-Based Face Recognition Models
* Git & GitHub

## System Workflow

1. Collect student facial images.
2. Generate facial encodings using a pretrained face recognition model.
3. Detect faces from a live webcam feed.
4. Compare detected faces with stored encodings.
5. Identify registered students.
6. Record attendance with:

   * Student Name
   * Subject
   * Date
   * Time
7. Prevent duplicate entries for the same student on the same day.

## Project Structure

```text
AI-Face-Recognition-Attendance-System/
│
├── collect_data.py
├── encode_faces.py
├── recognize.py
├── encodings.pickle
├── attendance.csv
├── requirements.txt
├── dataset/
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/AI-Face-Recognition-Attendance-System.git
cd AI-Face-Recognition-Attendance-System
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Project

Collect training images:

```bash
python collect_data.py
```

Generate face encodings:

```bash
python encode_faces.py
```

Start attendance system:

```bash
python recognize.py
```

## Future Enhancements

* MySQL/PostgreSQL Integration
* Flask/Django Web Dashboard
* Attendance Analytics
* Cloud Deployment (AWS/GCP)
* Mobile Application Support
* Role-Based Access Control
* API Integration using FastAPI

## Performance Metrics

The system can be evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* False Accept Rate (FAR)
* False Reject Rate (FRR)
* Latency
* Throughput (FPS)

## Research Contribution

This project was developed as part of an academic research study focusing on the application of Artificial Intelligence and Computer Vision for automated attendance management systems.

## Author

Khushi Raj

B.Tech Computer Science & Engineering (Software Engineering)

Jain University

## License

This project is intended for educational and research purposes.
