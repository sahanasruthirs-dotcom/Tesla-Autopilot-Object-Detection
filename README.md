# Tesla Autopilot Clone: Road Object Detection with YOLOv8

A computer vision project that detects road objects in driving video using a pretrained YOLOv8 model, inspired by the perception stage of driver-assistance systems.

## Overview
The notebook reads a recorded road-driving video frame by frame, runs YOLOv8 object detection on each frame, and writes an annotated output video showing bounding boxes, class labels and confidence scores. It detects cars, trucks, buses, motorcycles, bicycles and pedestrians.

## Technologies Used
- Python
- YOLOv8 (Ultralytics): pretrained `yolov8s` model
- PyTorch: deep learning framework
- OpenCV: video reading and frame drawing
- Google Colab / Jupyter Notebook

## Implementation Details
1. Upload a recorded road video.
2. Load the pretrained YOLOv8s model.
3. Read the video frame by frame with OpenCV.
4. Run detection on each frame.
5. Draw bounding boxes, class labels and confidence scores.
6. Save the frames as an annotated output video.
7. Review the output to verify the detections visually.

The model is used with pretrained weights and is not fine-tuned for this project.

## Results
The output video marks detected road users with labeled bounding boxes and confidence scores. Detections were checked visually on a recorded road scene.

Add a sample frame to an `images/` folder:
```
![Sample detection](images/sample_detection.png)
```
Formal metrics (precision, recall, mAP) are not reported because no labeled evaluation dataset was used.

## Project Structure
```
Tesla-Autopilot-Object-Detection/
├── Tesla_Autopilot_Clone.ipynb   # Detection pipeline
├── requirements.txt
└── README.md
```

## Setup Instructions
```bash
git clone https://github.com/sahanasruthirs-dotcom/Tesla-Autopilot-Object-Detection.git
cd Tesla-Autopilot-Object-Detection
pip install -r requirements.txt
```

## Usage
1. Open `Tesla_Autopilot_Clone.ipynb` in Google Colab or Jupyter.
2. Upload your road-driving video and set its file name in the notebook.
3. Run all cells. The annotated video is saved at the end and can be downloaded.

## Limitations
- Not a complete autonomous driving system and does not control a vehicle.
- Pretrained weights may miss or misclassify objects in poor lighting, at long distance, or in unusual scenes.
- High-resolution video can be slow to process on a CPU.

## Future Improvements
- Fine-tune YOLOv8 on a road-scene dataset
- Evaluate with labeled data (mAP, precision, recall)
- Add object tracking across frames
- Add lane detection and traffic-sign recognition
- Optimize for real-time inference

## Author
**Sahana Sruthi R.S.** · B.Tech CSE (AI & Data Analytics)
[LinkedIn](https://www.linkedin.com/in/sahana-sruthi-r-s-4612b4315) · [Portfolio](https://sahanasruthirs-dotcom.github.io)
