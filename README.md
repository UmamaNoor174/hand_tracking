**Real-Time Hand Tracking System 🖐️💻**  

A foundational Computer Vision application that detects and tracks human hands in real-time using a webcam. Built with MediaPipe and OpenCV, this script identifies hand landmarks and visualizes the skeletal structure of the hand.

📌 **Project Overview**  

Hand tracking is a key technology for gesture-based interaction and sign language recognition. This project processes live video frames to identify 21 unique hand landmarks, providing a high-speed and accurate solution for touchless computer control.

✨ **Key Features**  

1. 21 Landmark Detection: Maps each finger joint and palm point with high precision.

2. Real-Time Performance: Optimized for low-latency tracking suitable for interactive applications.

3. Natural Interaction: Includes horizontal image flipping to provide a mirror-like user experience.

4. Skeletal Visualization: Draws connections between landmarks to show the hand's structure clearly.

🛠️ **Technical Stack**   

1. Language: Python 3.11

2. Core Libraries:

3. OpenCV: Used for video capturing, color space conversion, and rendering.

4. MediaPipe: Google's framework for high-fidelity hand landmark detection.

**Setup and Installation**
1. Clone the Repository:
Bash
git clone https://github.com/UmamaNoor174/hand-tracking-basic.git
cd hand-tracking-basic

2. Install Dependencies:
Make sure you have the required libraries:
Bash
pip install opencv-python mediapipe

3. Run the Script:
Bash
python hand_tracking.py

🎮 **Operational Guide**

1. Launch: Execute the script to open the webcam feed.

2. Interaction: Move your hand in front of the camera; the system will automatically overlay the tracking landmarks.

3. Exit: Press the 'q' key on your keyboard to close the application safely.

🎓 **Academic Context**  

This project serves as a building block for advanced AI research in the Department of Information Technology. It contributes to the broader development of Student Behaviour Monitoring Systems, where gesture analysis is used to identify specific actions.

👤 **Developer**
Umama Noor
