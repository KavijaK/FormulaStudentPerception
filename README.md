# FormulaStudentPerception

Standalone showcase of the perception side of a Formula Student autonomous vehicle project.

I isolated my contribution into this separate repository so the perception work can be shown independently in a portfolio or CV.

## Project summary

This project focuses on cone perception for an autonomous Formula Student car.
It combines camera-based object detection, depth-based localization, LiDAR-based cone detection,
and a fusion layer that merges both sensing paths into a single cone output.

The stack also includes simulation support and Foxglove visualization so the full perception pipeline
can be demonstrated and inspected in real time.

## What the system does

- Detects cones from camera images using YOLO.
- Converts detections into 3D cone estimates using depth information and camera calibration.
- Detects cones from LiDAR scans.
- Fuses camera and LiDAR cone estimates into one output stream.
- Publishes visualization markers for debugging and RViz use.
- Starts alongside EUFS simulation and Foxglove Bridge for end-to-end testing.

## My contribution

- Separated the perception work into a standalone ROS 2 workspace.
- Unified the perception launch flow so the sim, visualization, and perception nodes can run together.
- Added Foxglove Bridge support for live monitoring.
- Integrated EUFS launcher startup so the perception stack can be demonstrated in simulation.

## Screenshots

![Perception screenshot 1](screenshots/Screenshot%20from%202026-06-01%2002-57-22.png)

![Perception screenshot 2](screenshots/Screenshot%20from%202026-06-01%2002-57-52.png)

![Perception screenshot 3](screenshots/Screenshot%20from%202026-06-01%2003-00-49.png)# FormulaStudentPerception

Standalone showcase of the perception side of a Formula Student autonomous vehicle project.

## Project summary

This project focuses on cone perception for an autonomous Formula Student car.
It combines camera-based object detection, depth-based localization, LiDAR-based cone detection,
and a fusion layer that merges both sensing paths into a single cone output.

The stack also includes simulation support and Foxglove visualization so the full perception pipeline
can be demonstrated and inspected in real time.

## What the system does

- Detects cones from camera images using YOLO.
- Converts detections into 3D cone estimates using depth information and camera calibration.
- Detects cones from LiDAR scans.
- Fuses camera and LiDAR cone estimates into one output stream.
- Publishes visualization markers for debugging and RViz use.
- Starts alongside EUFS simulation and Foxglove Bridge for end-to-end testing.

## My contribution

- Separated the perception work into a standalone ROS 2 workspace.
- Unified the perception launch flow so the sim, visualization, and perception nodes can run together.
- Added Foxglove Bridge support for live monitoring.
- Integrated EUFS launcher startup so the perception stack can be demonstrated in simulation.

## Build and run

```bash
cd ~/Downloads/FormulaStudentPerception
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch falcon_cone_perception perception.launch.py
```

To run without the EUFS GUI:

```bash
ros2 launch falcon_cone_perception perception.launch.py eufs_gui:=false gui:=false
```

## Screenshots

![Perception screenshot 1](screenshots/Screenshot%20from%202026-06-01%2002-57-22.png)

![Perception screenshot 2](screenshots/Screenshot%20from%202026-06-01%2002-57-52.png)

![Perception screenshot 3](screenshots/Screenshot%20from%202026-06-01%2003-00-49.png)
