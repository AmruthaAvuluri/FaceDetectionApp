# Face Detection using OpenCV

This project is a simple real-time face detection application built using Python and OpenCV. It uses a pre-trained Haar Cascade classifier to detect human faces through a webcam.

## Features
- Real-time face detection using webcam
- Uses OpenCV Haar Cascade classifier
- Draws rectangles around detected faces
- Lightweight and easy to run

## Technologies Used
- Python
- OpenCV

## Requirements
Before running the project, install the required library:

pip install opencv-python

## How It Works
The program accesses the system webcam and continuously reads video frames. Each frame is converted to grayscale and passed to a Haar Cascade face detection model. When faces are detected, rectangles are drawn around them and displayed in a live window.

## How to Run
1. Clone the repository:

git clone https://github.com/your-username/face-detection.git

2. Navigate to the project folder:

cd face-detection

3. Run the Python file:

python face_detect.py

4. Press **Q** on the keyboard to close the application.

## File Structure

face-detection/
│
├── face_detect.py
└── README.md

## Output
The webcam window opens and highlights detected faces with a blue rectangle in real time.

## Future Improvements
- Detect multiple faces more efficiently
- Add smile or eye detection
- Save detected faces as images
- Integrate with attendance systems

## License
This project is open source and available for learning and educational purposes.
