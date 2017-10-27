### Goal
1. Describe why 2d point cloud projection on camera image is useful
2. Describe how this is done

### Why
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
* Image![Bird Eye View](https://github.com/david-woo-instacart/self-driving-cars/blob/master/images/point_cloud_projection/bird_eye_view.png)


