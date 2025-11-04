**Virtual Paint Brush using Hand Tracking and Mediapipe**

This Project is an interactive computer vision application that allows users to draw in real time using only hand gestures, eliminating the need for a physical mouse or stylus. Built with Python, it leverages OpenCV for image processing and MediaPipe for robust hand landmark detection.
The system identifies fingertip positions to recognize gestures—when the index finger is raised, it enables drawing mode to create digital strokes on a virtual canvas, while a combination of the index and middle fingers activates selection mode for changing brush color or position. Additionally, an eraser mode is implemented, triggered by a specific middle finger gesture, allowing users to remove unwanted parts of their drawing seamlessly.
The drawn output is maintained on a transparent layer and combined with the live camera feed to create an augmented reality painting experience.
