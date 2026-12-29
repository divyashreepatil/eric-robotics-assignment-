# eric-robotics-assignment-
YOLOv8-based object detection and approximate distance estimation using BDD100K dataset.

# Object Detection and Distance Estimation for Robotics Navigation

## Overview

This project implements an object detection and approximate distance-estimation system using YOLOv8 and the BDD100K dataset.

The system detects road objects and displays bounding boxes along with their estimated distances. The project demonstrates a basic computer vision pipeline that can support robotics navigation applications.

## Technologies Used

- Python
- YOLOv8 (Ultralytics)
- OpenCV
- PyTorch
- NumPy
- BDD100K Dataset
- Kaggle Notebook

## Object Detection Classes

The model detects the following 8 classes:

- Traffic Sign
- Traffic Light
- Car
- Truck
- Bus
- Motorcycle
- Bicycle
- Person

## Project Workflow

1. Loaded and explored the BDD100K dataset.
2. Extracted and processed annotation files.
3. Converted annotations into YOLO format.
4. Prepared training and validation datasets.
5. Configured the dataset using a YAML file.
6. Trained the YOLOv8n model.
7. Evaluated the model using Precision, Recall, mAP@50 and mAP@50-95.
8. Tested object detection with different confidence and IoU settings.
9. Estimated object distances using the pinhole camera model.
10. Compared inference speed on CPU and GPU.
11. Combined object detection and distance estimation into a single pipeline.

## Distance Estimation

The project uses the monocular pinhole camera model.

**Formula:**

`Distance = (Focal Length × Real Object Height) / Object Height in Pixels`

An assumed focal length of 700 pixels and approximate real-world object heights are used.

**Note:** The estimated distances are approximate and not verified real-world measurements. Accurate results require camera calibration and known object dimensions.

## Model Evaluation

The model is evaluated using:

- Precision
- Recall
- mAP@50
- mAP@50-95

Inference speed is also compared between CPU and GPU.

## How to Run

This project was developed using Kaggle Notebook.

1. Open Kaggle and create a new notebook.
2. Add the BDD100K 10K dataset.
3. Upload or open the project notebook.
4. Install the required Ultralytics package.
5. Run the notebook cells in sequence.
6. Train the model and test object detection and distance estimation.

Dataset paths may need to be modified when running outside Kaggle.

## Repository Structure

- `eric-robotics-assignment.ipynb` – Complete implementation and experiments.
- `README.md` – Project description and instructions.

## Conclusion

This project demonstrates YOLOv8-based road object detection and approximate monocular distance estimation, combining model training, evaluation and visualization in one pipeline.
