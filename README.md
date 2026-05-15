# 🖼️ Image Translation using Python & OpenCV

This project demonstrates basic image processing using Python, OpenCV, and Matplotlib inside a Jupyter Notebook (`.ipynb`).

The notebook captures an image from the webcam, saves it locally, and displays it using Matplotlib after converting the image from BGR to RGB format.

---

# 📌 Features

- Webcam image capture
- Image saving using OpenCV
- Image display using Matplotlib
- BGR to RGB conversion
- Error handling for missing images
- Beginner-friendly image processing workflow

---

# 🛠️ Technologies Used

- Python
- OpenCV
- Matplotlib
- Jupyter Notebook

---

# 📂 Project Workflow

1. Open webcam using OpenCV
2. Capture a frame
3. Save the captured image
4. Load the saved image
5. Convert image color format
6. Display the image using Matplotlib

---

# 📦 Required Libraries

Install the following libraries before running the notebook:

```bash
pip install opencv-python matplotlib
```

---

# 💻 Python Code

```python
import cv2
import matplotlib.pyplot as plt
import os

# Open webcam
cap = cv2.VideoCapture(0)

# Capture image
ret, frame = cap.read()

# Save image if captured successfully
if ret:
    cv2.imwrite("captured_frame.jpg", frame)
    print("Image captured successfully!")
else:
    print("Failed to capture image.")

# Release webcam
cap.release()

# Check if image file exists
if os.path.exists("captured_frame.jpg"):

    # Read image
    image = cv2.imread("captured_frame.jpg")

    # Check if image loaded correctly
    if image is not None:

        # Display image
        plt.imshow(image[:, :, ::-1])   # Convert BGR to RGB
        plt.title("Captured Image")
        plt.axis("off")
        plt.show()

    else:
        print("Error: Failed to load image.")

else:
    print("Error: Image file not found.")
```

---

# ▶️ How to Run

1. Open the Jupyter Notebook
2. Run all cells step by step
3. Allow webcam access if prompted
4. The captured image will be displayed successfully

---

# ⚠️ Common Error

## Error

```python
TypeError: 'NoneType' object is not subscriptable
```

## Cause

The image was not loaded properly using `cv2.imread()`.

## Fix

- Ensure the image path is correct
- Verify that the webcam captured the image successfully
- Check whether the image file exists in the project folder

---

# ✅ Output

The notebook successfully:

- Captures an image from webcam
- Saves it locally
- Displays the image using Matplotlib

---

# 🌟 Learning Outcomes

Through this project, we learn:

- Basics of OpenCV
- Image handling in Python
- Webcam integration
- Image visualization techniques
- Error handling in image processing

---

# 🚀 Future Improvements

- Add grayscale conversion
- Apply image filters
- Implement edge detection
- Real-time webcam processing
- Add image transformation techniques

---

