 Facial Recognition System using OpenCV (LBPH)
This project implements a Facial Recognition System using OpenCV’s classical approach. It detects faces and recognizes individuals based on a trained dataset using the LBPH (Local Binary Patterns Histogram) algorithm.

📌 Overview
The system performs:

Face detection using Haar Cascade
Face recognition using LBPH algorithm
It trains on labeled face images and predicts the identity of faces in new images.

🎯 Objective
Detect faces from images
Train a recognition model using labeled data
Predict and display identities of detected faces
📚 Theory
LBPH Face Recognizer
Works on grayscale images
Extracts local binary patterns from face regions
Creates histograms for recognition
Compares histograms to identify faces
Haar Cascade
Used for detecting face regions
Fast and suitable for real-time detection
⚙️ Workflow / Pipeline
Import libraries (OpenCV, NumPy)
Load Haar Cascade for face detection
Prepare training dataset (images + labels)
Convert images to grayscale
Detect faces from training images
Extract face regions and assign labels
Train LBPH face recognizer
Load test image
Detect faces in test image
Predict label and confidence
Draw rectangle and display predicted name
💻 Code Flow (as implemented)
recognizer = cv2.face.LBPHFaceRecognizer_create()
recognizer.train(faces, np.array(labels))

faces_detected = face_cascade.detectMultiScale(gray, 1.3, 5)

for (x, y, w, h) in faces_detected:
    roi = gray[y:y+h, x:x+w]
    label, confidence = recognizer.predict(roi)
 
