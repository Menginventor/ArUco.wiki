# Preface
This repository is summarised from OpenCV based ArUco library developed by Rafael Muñoz and Sergio Garrido. 
It mostly use for pose estimation by using binary square fiducial markers called ArUco Tag.

<img src="https://github.com/Menginventor/ArUco/blob/master/Picture/ExampleImage.png" width="500" >

ArUco work by detect edges of square tag and identify its ID ,with these process ArUco can provide Tag's position, Orientation and ID so it can read multiple tags with different ID. To follow this interaction you must familiar with python's package , OpenCV and referent frame transformation.

The preprocess for implement ArUco seem like OpenCV as following.
# PreProcess
## 1. Camera calibration
<img src="https://github.com/Menginventor/ArUco/blob/master/Picture/Distortion%20SWARD.jpg" width="500" >

