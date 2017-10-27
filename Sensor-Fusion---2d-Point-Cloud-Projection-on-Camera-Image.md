### Goal
1. Describe why 2d point cloud projection on camera image is useful
2. Describe how this is done

### Why
1. Obstacle detection. Cars need to know what is around them.
2. Obstacle localization. Cars then need to know the distance between them and the obstacles.
3. Obstacle detection and localization means cars need to [detect objects in 3d](https://www.cv-foundation.org/openaccess/content_iccv_2013/papers/Lin_Holistic_Scene_Understanding_2013_ICCV_paper.pdf). If they can detect in 3d they can better interact with obstacles. Imagine parallel parking, or lane passing.
4. Where do 2d boxes fail? how to 3d boxes help?
3. Cameras are cheap and available. Often can detect images but are not good at telling distance.
4. Solution: monocular 3D object detection. Often robots may only have one camera.
1. Camera images are useful for image classification : car, pedestrian, traffic light, bicycle
2. However, it is hard to tell the distance. Is a car further away or just smaller in size?
3. LiDAR can tell us the distance, how far something is away. However, some short comings, the frequency at which we can get LiDAR is lower, for further away points we may only have a few point cloud points and also may not give us the entire 3d body of a image ( i.e just the front of the car). LiDAR is great with depth but may not be comprehensive with image classification.

### How
1. Calibration files are needed. This is done in a few steps, the best is to think of the different coordinates
* a) 3d Lidar Coordinates to 3d Camera Coordinates. Lidar position vs Camera position. ( This is fixed body transformation : translation, rotation)
* b) 3d Camera Coordinates to 2d Image Coordinates. Image coordinates is what the camera sees (i.e what your eye sees, this is done through projection ( i.e keep width and height and use depth to scale image)
* c) 2d Image coordinates to pixel coordinates. Finally, pixel coordinates is what camera outputs ( i.e camera sees images upside down) This is done through most rotation and scaling

### Some examples and working code
Let's do this in steps
* 1. Show in point cloud coordinates [Example](https://github.com/david-woo-instacart/self-driving-cars/blob/master/plane-segmentation-2d-projection/KITTI_projection_v5_Tutorial.ipynb) 
* ![Bird Eye View](https://github.com/david-woo-instacart/self-driving-cars/blob/master/images/point_cloud_projection/bird_eye_view.png)
* Car moves from left to right and you can clearly see the 3 cars in front of it
* Next show 3d point cloud on camera image. also in same file
* 3d point cloud X homogenous coordinates X normalization = 2d pixel coordinates
* Give intuition on homogenous coordinates

Practical Notes
* Point cloud gives alot of data per frame. 116k points per frame. this is alot of data and increases volume to process. often we may want to down size this
* Often times, we think of region of interest as well


