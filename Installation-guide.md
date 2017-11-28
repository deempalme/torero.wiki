## Installation guide for Ubuntu

### Installing Boost

Boost libraries must be installed. To install them, use the following commands in ubuntu terminal:

```Shell
sudo apt-get install libboost-all-dev
sudo apt-get install aptitude
aptitude search boost
```

___

### Installing Eigen

It is necessary to install Eigen 3 version 3.3.4 or change the version at CMakeLists.txt in the main folder of "Torero":

#### Changing the Eigen version

1. Open the file CMakeLists.txt located in the "Torero" main folder
2. Go to the line
   ```CMake
   find_package(Eigen3 3.3.4 COMPONENTS Core Geometry REQUIRED)
   ```
3. Change the version of Eigen, example:
   ```CMake
   find_package(Eigen2 2.1.1 COMPONENTS Core Geometry REQUIRED)
   ```
4. Don't forget to change also the lines (if necessary):
   ```CMake
   include_directories(${EIGEN3_INCLUDE_DIR})

   ...

   Eigen3::Eigen
   ```
5. Change all the Eigen3 `#includes` inside the project (if is necessary)
   ```C++
   #include "Eigen/Core"
   #include "Eigen/Geometry"
   ```

#### Downloading and installation of Eigen

1. Download eigen from [http://eigen.tuxfamily.org](http://eigen.tuxfamily.org)
2. Unzip the file
3. Open that folder and create inside a folder called "build"
   - Ubuntu terminal:
     ```
     cd <eigen_folder>
     mkdir buiild
     ```
4. Open the "build" folder
   - Ubuntu terminal:
     ```
     cd build
     ```
5. Execute cmake and compile
   - Ubuntu terminal:
     ```
     cmake ..
     make
     ```
6. Install
   - Ubuntu terminal:
     ```
     sudo make install
     ```
7. Clean unused files
   - Ubuntu terminal:
     ```
     make clean
     ```
8. You can delete the unzipped folder

___

### Installing OpenGL

  If is the first time using OpenGL it is necessary to install mesa and other libraries.

  1. Open ubuntu terminal and introduce:
     ```shell
     sudo apt-get install mesa-common-dev mesa-utils mesa-utils-extra \
                          libgl1-mesa-dev libglapi-mesa xorg-dev libglu1-mesa-dev

     ```

#### Installation of the latest Graphics' card drivers

  This visualization version works only with OpenGL 4.2 or supperior, most of new processors support it. **To increase performance** always use the graphics' card if you have one.


##### Steps to install latest drivers

  1. Go to ubuntu terminal and introduce the next command:
     ```
     sudo add-apt-repository ppa:graphics-drivers/ppa
     ```
  2. Go to System __settings > Software & Updates > Additional Drivers__
  3. Choose the newest available version
  4. Click in the button __Apply changes__
  5. Restart the computer

___
<br/>

## Adding the library to your project

  You must copy the **torero** folder (*or make a link [ubuntu] or shortcut [windows]*) into your project's folder and add/modify the next lines in your **CMakeLists.txt**:

```Cmake
# Tripe points (...) represent possible content that may 
# already exist in your CMakeLists.txt
...
# Replace <torero_folder_path> with the actual folder path
add_subdirectory(<torero_folder_path>)
include_directories(${TORERO_DIRS})
...
# Replace <project_name> with the actual project name
target_link_libraries(<project_name>
  ...
  ${TORERO_LIB}
  ...
)
...
```
<br/><br/>

