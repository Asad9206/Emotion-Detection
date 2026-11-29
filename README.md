# Real-Time Facial Emotion Detection

A Python-based computer vision project that uses a webcam to detect faces and classify facial expressions into seven emotion categories in real time.

The project uses **OpenCV** for webcam access and face detection, along with a pre-trained **Keras/TensorFlow deep learning model** for facial expression classification.

## Features

- Real-time face detection using a webcam.
- Face detection using the Haar Cascade classifier.
- Facial image preprocessing using grayscale conversion and resizing.
- Emotion classification using a pre-trained deep learning model.
- Live display of detected faces with bounding boxes and predicted emotion labels.
- Separate execution scripts for Windows and macOS.

## Emotion Categories

The model classifies facial expressions into seven categories:

1. Angry
2. Disgust
3. Fear
4. Happy
5. Sad
6. Surprise
7. Neutral

**Note:** These are predictions based on visible facial patterns and should not be considered reliable measurements of a person's actual emotional state.

## Technologies Used

- Python
- OpenCV
- TensorFlow
- Keras
- NumPy
- Haar Cascade Classifier
- Deep Learning
- Computer Vision

## Project Structure

```text
Emotion-Detection/
│
├── emotion_detection.py
├── windows_verion_code.PY
├── emotion_model.hdf5
├── haarcascade_frontalface_default.xml
└── README.md
```

| File | Description |
|---|---|
| `emotion_detection.py` | Python script for running emotion detection on macOS. |
| `windows_verion_code.PY` | Python script for running emotion detection on Windows. |
| `emotion_model.hdf5` | Pre-trained deep learning model used for emotion classification. |
| `haarcascade_frontalface_default.xml` | Haar Cascade classifier used for frontal face detection. |
| `README.md` | Project documentation. |

Keep the model and Haar Cascade files in the same project directory as the Python scripts.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Asad9206/Emotion-Detection.git
```

Navigate to the project directory:

```bash
cd Emotion-Detection
```

### 2. Create a Virtual Environment

Python 3.11 is recommended.

**Windows:**

```bash
py -3.11 -m venv ai_env
```

**macOS:**

```bash
python3.11 -m venv ai_env
```

### 3. Activate the Virtual Environment

**Windows — Command Prompt:**

```bash
ai_env\Scripts\activate
```

**Windows — PowerShell:**

```powershell
.\ai_env\Scripts\Activate.ps1
```

**macOS:**

```bash
source ai_env/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install opencv-python tensorflow keras numpy
```

## Running the Project

Choose the Python script according to your operating system.

### Windows

```bash
python windows_verion_code.PY
```

### macOS

```bash
python emotion_detection.py
```

Once the application starts:

1. Your webcam will open.
2. Position your face in front of the camera.
3. The application will detect your face.
4. The predicted emotion label will appear above the detected face.
5. Press **Q** to close the application.

## How the Project Works

The application follows these steps:

1. **Video Capture:** OpenCV captures live video frames from the webcam.
2. **Grayscale Conversion:** Each video frame is converted into grayscale.
3. **Face Detection:** The Haar Cascade classifier identifies faces in the video frame.
4. **Image Preprocessing:** Detected face regions are resized to 64 × 64 pixels and normalized.
5. **Emotion Prediction:** The preprocessed image is passed to the pre-trained Keras model.
6. **Classification:** The model predicts the emotion category with the highest prediction score.
7. **Visualization:** OpenCV displays a bounding box around the detected face along with the predicted emotion label.

## Troubleshooting

### Webcam Not Opening

- Ensure that your webcam is connected and functioning.
- Close other applications that may be using the webcam.
- Allow camera permissions for your terminal or IDE.
- Try changing the camera index from `0` to `1` in the Python script if necessary.

### Model File Not Found

Ensure that `emotion_model.hdf5` is present in the project directory.

### Haar Cascade File Not Found

Ensure that `haarcascade_frontalface_default.xml` is present in the project directory.

### Missing Python Modules

Activate your virtual environment and install the required dependencies:

```bash
python -m pip install opencv-python tensorflow keras numpy
```

## Limitations

- Requires a working webcam for real-time detection.
- Detection accuracy may be affected by lighting conditions, camera quality, face orientation, and obstructions.
- Predictions depend on the trained model and may not always be accurate.
- The model's training dataset, training procedure, and evaluation metrics are not documented in the supplied project files.
- The application is intended for educational and demonstration purposes, not for medical, psychological, or other high-stakes decisions.

## License

The Haar Cascade XML file contains an Intel license notice associated with the OpenCV face detector. Review the applicable license terms for the supplied model and other project components before redistributing them. No separate project-wide license is specified.

## Author

**Asad9206**

GitHub: [https://github.com/Asad9206](https://github.com/Asad9206)

## Repository

[Emotion Detection – GitHub](https://github.com/Asad9206/Emotion-Detection)
