<img src="images/intro.gif" alt="Animated intro">

## Introduction
*(spanish: [\[ʈɒˈɾɛɾɔ\]](https://translate.google.com/#es/de/Torero%20torea%20al%20toro%20en%20el%20toreo.). Improved visualization with no Qt's Libraries dependecy*

**Torero** is a multi-platform graphical visualizer based on OpenGL, GLSL and GLFW. It was developed performance-wise and it should achieve maximum performance peak if a multi-core processor and Graphics Card are available in your system. This current version only supports configuration through code.

You should read the <a href="Installation guide">installation guide</a> to setup all the necessary libraries and get your Visualizer ready to run.

Don't forget to observe which <a href="Coordinate-systems">Coordinate systems</a> the visualizer uses.

There are guides for each section of the API:

  * <a href="Core">Core</a> – Main window handler, controls the program's screen where everything is displayed.
  * <a href="Point-Cloud-Manager">Point Cloud Manager</a> – Handles **point clouds**, it could accept different data structure inputs compatible with ROS, PCL and onwer defined data structure.
  * <a href="Object-Manager">Object Manager</a> – Handles objects suchlike **boxes**, **cylinders**, **squares** and **circles**.
  * <a href="Trajectory-Manager">Trajectory Manager</a> – Handles **trajectories**, **paths** or **lines**.
  * <a href="Ground-Manager">Ground Manager</a> – Handles the **ground** (*2D* or *3D*).
  * <a href="3D-Models-Manager">3D Models Manager</a> – Handles **three-dimensional models** created with design software, suchlike, *blender*, *SolidWorks*, etc.
