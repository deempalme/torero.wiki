## Introduction

**Torero** is a multi-platform graphical visualizer based in OpenGL, GLSL and GLFW. It was developed performance-wise and it should achieve maximum performance peak if multi-core processors and OpenCL/CUDA are available in your system. This current version only supports configuration through code.

You should read the [[installation guide|1 Installation guide]] to setup all the necessary libraries and get your Visualizer ready to run.

There are guides for each section of the API:

  * [[Core|2-core]] – Main window.
  * Point cloud – Point cloud handler,displays point clouds, it could accept different data structure inputs compatible with ROS, PCL and onwer defined data structure.

## Coordinate systems
The visualizer uses three different coordinate systems, the axes differ from standard mathematical coordinate model.

### Vehicle frame
The vehicle coordinate system moves and rotates with the vehicle, the center is located at the middle of the rear tire's axis.

### Navigation frame
The Navigation coordinate system moves with the vehicle but **does not rotate**, the **Y axis** is always pointing **east**, the center is located at the middle of the rear tire's axis.

### Fixed frame
The Fixed coordinate system **does not move or rotate**, the **Y axis** is always pointing **east**, the center is located at the **Latitude 0°** and **Longitude 0°**.