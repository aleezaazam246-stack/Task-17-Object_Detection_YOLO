# Object Detection using YOLOv8

## Project Overview

This project implements an object detection system using the pretrained YOLOv8 model. The model detects multiple objects in an input image and displays bounding boxes, class labels, and confidence scores. The system uses transfer learning with pretrained weights, so no additional training is required.

---

## Features

* Object detection using YOLOv8
* Upload and process custom images
* Detect multiple objects in a single image
* Display bounding boxes and class labels
* Show confidence scores
* Count detected objects
* Save the detected output image

---

## Technologies Used

* Python
* YOLOv8
* Ultralytics
* OpenCV
* Matplotlib

---

## Project Structure

```text
Object_Detection_YOLO/
│── detect.ipynb
│── test.jpg
│── detected_image.jpg
│── requirements.txt
│── README.md
```

---

## Workflow

1. Install the required libraries.
2. Load the pretrained YOLOv8 model.
3. Upload an input image.
4. Detect objects in the image.
5. Display bounding boxes with class labels.
6. Show confidence scores and object count.
7. Save the detected image.

---

## How to Run

1. Open the notebook in Google Colab.
2. Run all cells in order.
3. Upload an image containing common objects.
4. View the detection results.
5. Download the detected image.

---

## Example Output

* Person (0.95)
* Car (0.91)
* Chair (0.88)

The output image contains bounding boxes around all detected objects.

---

## Limitations

* Detection quality depends on the uploaded image.
* The pretrained model detects only objects from the COCO dataset.
* Documents, certificates, and screenshots may not contain detectable objects.

---

## Future Improvements

* Real-time webcam detection.
* Video object detection.
* Custom YOLO model training.
* Streamlit web application.
* Object tracking and counting.

---

## Conclusion

This project demonstrates how a pretrained YOLOv8 model can accurately detect multiple objects in images. It provides a fast and efficient object detection solution with minimal setup.
