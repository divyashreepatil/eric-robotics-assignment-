# ERIC Robotics Assignment – Object Detection and Distance Estimation

## Overview

This project implements a road object detection and approximate distance-estimation system using **YOLOv8** and the **BDD100K dataset**.

The main objective is to detect different road objects from images and estimate their approximate distance from the camera. The system displays detected objects using bounding boxes, class labels, confidence scores, and estimated distances.

This project demonstrates a basic computer vision pipeline that can be useful in robotics navigation and road-scene understanding applications.

## Technologies Used

- **Programming Language:** Python
- **Object Detection:** YOLOv8 (Ultralytics)
- **Computer Vision:** OpenCV
- **Deep Learning:** PyTorch
- **Numerical Operations:** NumPy
- **Dataset:** BDD100K
- **Development Environment:** Kaggle Notebook

## Object Detection Classes

The model detects the following 8 road-object classes:

1. Traffic Sign
2. Traffic Light
3. Car
4. Truck
5. Bus
6. Motorcycle
7. Bicycle
8. Person

## Dataset

The project uses the **BDD100K 10K dataset**, which contains diverse driving-scene images captured under different road and environmental conditions.

The dataset was used to prepare training and validation data for object detection.

### Dataset Preparation

The following preprocessing steps were performed:

1. Loaded and explored the dataset.
2. Extracted the annotation files.
3. Selected the required object detection classes.
4. Converted the annotations into YOLO format.
5. Prepared training and validation image directories.
6. Created a dataset YAML configuration file containing class names and dataset paths.

## System Architecture

The system follows a simple object detection and distance-estimation pipeline.

```text
        BDD100K Dataset
               |
               v
      Dataset Preprocessing
               |
               v
      Annotation Conversion
        (YOLO Format)
               |
               v
       Dataset Configuration
               |
               v
        YOLOv8n Training
               |
               v
       Trained Detection Model
               |
               v
          Input Image
               |
               v
       Object Detection
               |
               v
       Bounding Box Extraction
               |
               v
       Distance Estimation
               |
               v
     Final Annotated Output
  (Class + Confidence + Distance)
```

## Project Workflow

1. **Dataset Loading:** Loaded the BDD100K dataset and explored its structure.
2. **Annotation Processing:** Extracted the required object annotations.
3. **Data Conversion:** Converted the annotations into YOLO-compatible format.
4. **Dataset Configuration:** Created the YAML file for training and validation.
5. **Model Training:** Trained the YOLOv8n model using the prepared dataset.
6. **Model Evaluation:** Evaluated the model using Precision, Recall, mAP@50 and mAP@50-95.
7. **Detection Testing:** Tested object detection with different confidence and IoU settings.
8. **Distance Estimation:** Implemented approximate distance estimation using the pinhole camera model.
9. **Performance Comparison:** Compared inference speed on CPU and GPU.
10. **Final Integration:** Combined object detection and distance estimation into one pipeline to visualize the results.

## Object Detection Model

The project uses **YOLOv8n (Nano)**, a lightweight object detection model suitable for testing real-time computer vision applications.

The model was trained on the prepared BDD100K dataset to identify the selected road-object classes.

The trained model is used to:

- Detect objects in input images.
- Generate bounding boxes around detected objects.
- Identify the corresponding object class.
- Display the detection confidence score.

## Distance Estimation

The project uses a monocular distance-estimation approach based on the pinhole camera model.

The approximate distance is calculated using the following formula:

**Distance = (Focal Length × Real Object Height) / Object Height in Pixels**

Where:

- **Focal Length:** Assumed camera focal length in pixels.
- **Real Object Height:** Approximate physical height of the detected object.
- **Object Height in Pixels:** Height of the detected object's bounding box.

An assumed focal length of 700 pixels and approximate real-world object heights are used for the calculation.

### Important Note

The estimated distances are approximate and should not be considered verified real-world measurements.

The calculation depends on assumed camera parameters and object dimensions. More accurate results would require camera calibration and reliable knowledge of the actual dimensions of detected objects.

## Model Evaluation

The trained model is evaluated using standard object detection metrics:

- **Precision:** Measures how many predicted detections are correct.
- **Recall:** Measures how many actual objects are successfully detected.
- **mAP@50:** Measures detection accuracy at an IoU threshold of 0.50.
- **mAP@50-95:** Measures average precision across multiple IoU thresholds.

Inference speed is also compared between CPU and GPU to understand the model's performance on different hardware.

## Final Output

The final pipeline displays:

- Detected road objects.
- Bounding boxes around objects.
- Object class labels.
- Detection confidence scores.
- Approximate distance estimates.

This combines object detection and distance estimation into a single visual output.

## How to Run

This project was developed using Kaggle Notebook.

1. Open Kaggle and create a new notebook.
2. Add the BDD100K 10K dataset.
3. Upload or open the project notebook.
4. Install the required Ultralytics package.
5. Run the notebook cells in sequence.
6. Train the YOLOv8n model.
7. Test object detection and distance estimation using input images.


## Repository Structure

```text
ERIC-robotics-assignment/
│
├── eric-robotics-assignment.ipynb
│
└── README.md
```

- `eric-robotics-assignment.ipynb` – Contains the complete implementation, dataset preprocessing, model training, evaluation, distance estimation and testing.
- `README.md` – Project documentation and execution instructions.

## Limitations

- Distance values are approximate because assumed camera parameters and object dimensions are used.
- The model is trained on selected BDD100K classes rather than every available dataset category.

## Future Improvements

- Perform camera calibration for better distance estimation.
- Improve detection accuracy with additional training and parameter tuning.
- Explore depth estimation techniques for more reliable distance measurements.
- Integrate the system with a robotics platform for real-time navigation experiments.

## Conclusion

This project demonstrates a basic computer vision pipeline combining YOLOv8-based road object detection and approximate monocular distance estimation.

It covers dataset preprocessing, model training, evaluation, inference performance comparison and visualization of detected objects with estimated distances.

The implementation provides a foundation for exploring computer vision applications in robotics navigation and road-scene understanding.

Author

Full Name: Divyashree Anant Patil

Contact

Name: Divyashree Anant Patil

Phone: +91 7028159191

Email: divyashreepatil31@gmail.com

GitHub: https://github.com/divyashreepatil
