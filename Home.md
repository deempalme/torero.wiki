[[images/intro.gif|alt=Animated intro]]

## Introduction
*(spanish: [\[ʈɒˈɾɛɾɔ\]](https://translate.google.com/#es/de/Torero%20torea%20al%20toro%20en%20el%20toreo.). Improved visualization with no Qt's Libraries dependecy*

**Torero** is a multi-platform graphical visualizer based on OpenGL, GLSL and GLFW. It was developed performance-wise and it should achieve maximum performance peak if a multi-core processor and Graphics Card are available in your system. This current version only supports configuration through code.

You should read the [[installation guide|Installation guide]] to setup all the necessary libraries and get your Visualizer ready to run.

Don't forget to observe which [[coordinate systems|Coordinate-systems]] the visualizer uses.

There are guides for each section of the API:

  * [[Core|Core]] – Main window handler, controls the program's screen where everything is displayed.
  * [[Point Cloud Manager|Point-Cloud-Manager]] – Handles **point clouds**, it could accept different data structure inputs compatible with ROS, PCL and onwer defined data structure.
  * [[Object Manager|Object-Manager]] – Handles objects suchlike **boxes**, **cylinders**, **squares** and **circles**.
  * [[Trajectory Manager|Trajectory-Manager]] – Handles **trajectories**, **paths** or **lines**.
  * [[Ground Manager|Ground-Manager]] – Handles the **ground** (*2D* or *3D*).
  * [[3D Models Manager|3D-Models-Manager]] – Handles **three-dimensional models** created with design software, suchlike, *blender*, *SolidWorks*, etc.