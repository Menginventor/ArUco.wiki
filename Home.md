# Preface
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This repository is summarised from OpenCV based ArUco library developed by Rafael Muñoz and Sergio Garrido. 
It mostly use for pose estimation by using binary square fiducial markers called ArUco Tag.

<img src="https://github.com/Menginventor/ArUco/blob/master/Picture/ExampleImage.png" width="500" >

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ArUco work by detect edges of square tag and identify its ID ,with these process ArUco can provide Tag's position, Orientation and ID so it can read multiple tags with different ID. To follow this interaction you must familiar with python's package , OpenCV and referent frame transformation.

The preprocess for implement ArUco seem like OpenCV as following.
# Preprocess
## &nbsp;&nbsp;&nbsp;&nbsp;1. Camera calibration
<img src="https://github.com/Menginventor/ArUco/blob/master/Picture/Distortion%20SWARD.jpg" width="500" >

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ditorted image from http://swardtoolbox.github.io

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Camera's lens can cause distortion to captured image. Distorted image can decrease image processing performance such as line detection when computer searching for straight line but it seem like curved line when distorted.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Camera calibration are algorithm for compensate distortion (from lens in this case). This algorithms preform by find the matrix that transform distorted image to ideal image by capture image that contain specific geometry (normally use chess board) that computer can model and compare to raw image then finding coefficient matrix that made raw image seem like ideal as mush as possible. ( [See also](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html) )

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When apply calibration matrix output image will look like this.
<img src="https://github.com/Menginventor/ArUco/blob/master/Picture/Calibrated_SWARD.jpg" width="500" >

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calibrated image from http://swardtoolbox.github.io
 You will see every straight line seem like straight not

 