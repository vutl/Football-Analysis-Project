# Football Analysis Project

This project is a personal adaptation of the original Football Analysis Project by abdullahtarek (see the original here: https://github.com/abdullahtarek/football_analysis). I've made some custom changes to better fit my own needs and workflow.

## Overview
This project focuses on detecting and tracking football players, referees, and the ball in video footage using the YOLO object detection model. It also includes model training for improved accuracy. Players are assigned to teams by clustering t-shirt colors with KMeans, enabling analysis of ball possession statistics. Camera movement is estimated using optical flow, which helps in accurately tracking player movement. Perspective transformation is applied to convert pixel-based measurements into real-world distances, allowing calculation of player speed and distance covered. The project is designed to be approachable for both beginners and experienced ML engineers.

![Screenshot](output_videos/screenshot.png)

## Key Components
- YOLO: Object detection for players, referees, and the ball
- KMeans: Clustering for team color assignment
- Optical Flow: Camera movement estimation
- Perspective Transformation: Real-world distance measurement
- Speed & Distance: Per-player movement analytics

## Pretrained Models
- [YOLO v5 Trained Weights](https://drive.google.com/file/d/1DC2kCygbBWUKheQ_9cFziCsYVSRw6axK/view?usp=sharing)

## Example Video
- [Sample input video](https://drive.google.com/file/d/1t6agoqggZKx6thamUuPAIdN_1zR9v9S_/view?usp=sharing)

## Setup & Requirements
To run this project, make sure you have the following installed:
- Python 3.x
- ultralytics
- supervision
- OpenCV
- NumPy
- Matplotlib
- Pandas