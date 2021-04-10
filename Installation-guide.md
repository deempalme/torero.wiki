## Installation guide for Ubuntu

### Installing Boost

Boost libraries must be installed. To install them, use the following commands in ubuntu terminal:

```Shell
sudo apt-get install libboost-all-dev
sudo apt-get install aptitude
aptitude search boost
```
<br/>

___
<br/>

### Installing SDL2

GLFW is an Open Source, multi-platform library for OpenGL. It allow us to create **windows** and is the most important library in this project.

#### Downloading and installation of SDL2

1. Download GLFW's *source package* from [https://www.libsdl.org/download-2.0.php](https://www.libsdl.org/download-2.0.php)
2. Decompress the file contents
3. Open the main folder that should be called **SDL2-\*** and create inside a folder called "build" using **Ubuntu terminal**:
   ```
   cd <sdl_main_folder>
   mkdir build
   ```
4. Open the "build" folder
   ```
   cd build
   ```
5. Execute **configure** and compile (`-j 8` _is for compilation using multiple CPU cores, make sure you choose a number no bigger than your CPU's number of threads_)
   ```
   ../configure
   make -j 8
   ```
6. Install
   ```
   sudo make install
   ```
7. Clean unused files
   ```
   make clean
   ```
8. Don't forget to update the links and cache to the Ubuntu's libraries
   ```
   sudo ldconfig
   ```
9. You can delete the decompressed folder
<br/>

___
<br/>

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
<br/>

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

