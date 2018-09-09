# Debug Features Through Dynamic Reconfigure.
- Reset SLAM through dynamic reconfigure
- Enable/Disable live camera tracking. Default: Disabled.
- Enable/Disable outputting of the pointcloud rendered display as t topic. Default: Disabled.

# Pointcloud Viewer Additions.
- RGB Pointcloud Support.
- Integrated code with [@alexanderkoumis](https://github.com/alexanderkoumis/lsd_slam/tree/master) to allow for RGB slam. See [this issue thread](https://github.com/tum-vision/lsd_slam/issues/145#issuecomment-133881146) for a visualization.
- Outputting pointcloud viewer live display as a ROS topic at `lsd_slam/pc_image/compressed`
- Automatic Live Camera Tracking. Sets the current point cloud view to the current tracked location. Makes for nice visualization effects. See below.
![Image Input](http://omar-abid.com/wp_portfolio/wp-content/uploads/2018/09/input.gif)
![Pointcloud output](http://omar-abid.com/wp_portfolio/wp-content/uploads/2018/09/pc-camera-tracker.gif)

