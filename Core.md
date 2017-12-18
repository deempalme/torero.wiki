## Description
The section called **core** is "a must to have" if you want to use any of the other sections. It creates a GUI window and handles all events suchlike, mouse, keyboard and touch. Inside this class you will find a `Camera` object which you can handle and perform movements in the screen.

| Type | Code |
| --- | --- |
| Header | `#include "core.h"` |


### List of all public members

<table>
  <tbody>
    <tr>
      <th>Returns</th>
      <th>Member</th>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_isometric_view|Core#change-view-to-isometric-view]]()</td>
    </tr>
    <tr>
      <td><code>const Algebraica::mat4f&</code></td>
      <td>[[camera_matrix_perspective|Core#obtaining-the-perspective-transformation-matrix]]()</td>
    </tr>
    <tr>
      <td><code>const Algebraica::mat4f&</code></td>
      <td>[[camera_matrix_perspective_view|Core#obtaining-the-multiplied-matrix-between-perspective-and-view-matrices]]()</td>
    </tr>
    <tr>
      <td><code>const Algebraica::mat4f&</code></td>
      <td>[[camera_matrix_static_perspective_view|Core#obtaining-the-non-translated-multiplied-matrix-between-perspective-and-view-matrices]]()</td>
    </tr>
    <tr>
      <td><code>const Algebraica::mat4f&</code></td>
      <td>[[camera_matrix_view|Core#obtaining-the-view-transformation-matrix]]()</td>
    </tr>
    <tr>
      <td><code>const Algebraica::vec3f&</code></td>
      <td>[[camera_position|Core#obtaining-the-camera-position]](<code>const float pitch = 0.0f, const float yaw = 0.0f, const float roll = 0.0f</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_rotate|Core#rotating-the-camera]](<code>const float pitch = 0.0f, const float yaw = 0.0f, const float roll = 0.0f</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_set_position|Core#setting-camera-position]](<code>const float x = -12.0f, const float y = 0.0f, const float z = 5.0f</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_set_target|Core#setting-camera-target-position]](<code>const float x = 0.0f, const float y = 0.0f, const float z = 0.0f</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_set_up|Core#setting-camera-upwards-direction]](<code>const float x = 0.0f, const float y = 0.0f, const float z = 1.0f</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_set_zoom|Core#setting-cameras-zoom]](<code>const float zoom = 1.0f</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_top_view|Core#change-view-to-top-view]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[camera_translate|Core#translating-the-camera]](<code>const float x = 0.0f, const float y = 0.0f, const float z = 0.0f</code>)</td>
    </tr>
    <tr>
      <td><code>int</code></td>
      <td>[[execute|Core#execute-window]](<code>const bool infinite_loop = true</code>)</td>
    </tr>
    <tr>
      <td><code>int</code></td>
      <td>[[execute|Core#execute-window-with-extra-parameters]](<code>const bool infinite_loop = true, const int width, const int height, const std::string title = "Torero",
              const bool full_screen = true, const bool maximized = false</code>)</td>
    </tr>
    <tr>
      <td><code>const Algebraica::mat4f*</code></td>
      <td>[[fixed_frame|Core#obtaining-the-fixed-frame-transformation-matrix]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[full_screen|Core#full-screen-window]](<code>const bool make_full = true</code>)</td>
    </tr>
    <tr>
      <td><code>const GLfloat</code></td>
      <td>[[max_anisotropic_filtering|Core#maximum-anisotropic-filtering]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[maximize_window|Core#maximize-window]](<code>const bool maximized = true</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[message_handler|Core#displaying-messages-in-gui-and-terminalconsole]](<code>const std::string text, const Visualizer::Message message_type</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[minimize_window|Core#minimize-window]](<code>const bool minimized = true</code>)</td>
    </tr>
    <tr>
      <td><code>const Algebraica::mat4f*</code></td>
      <td>[[navigation_frame|Core#obtaining-the-navigation-frame-transformation-matrix]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[process_pending_events|Core#processing-pending-events]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[redraw_screen|Core#redrawing-the-windows-screen]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[restart_viewport|Core#restarting-the-screen-viewport]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[set_window_position|Core#window-position]](<code>const int x, const int y</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[set_window_size|Core#window-size]](<code>const int width, const int height</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[set_window_title|Core#window-title]](<code>const std::string title</code>)</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[swap_buffers|Core#changing-between-framebuffers-opengl]]()</td>
    </tr>
    <tr>
      <td><code>const Algebraica::mat4f*</code></td>
      <td>[[vehicle_frame|Core#obtaining-the-vehicle-frame-transformation-matrix]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[wait_for_events|Core#wait-for-events]]()</td>
    </tr>
    <tr>
      <td><code>void</code></td>
      <td>[[wait_for_events|Core#wait-for-events]](<code>const double timeout</code>)</td>
    </tr>
    <tr>
      <td><code>bool</code></td>
      <td>[[window_closing|Core#checking-if-window-is-closing]]()</td>
    </tr>
    <tr>
      <td><code>bool</code></td>
      <td>[[window_visibility|Core#checking-windows-visibility]]()</td>
    </tr>
  </tbody>
</table>

### List of all public signals

<table>
  <tbody>
    <tr>
      <th>Type</th>
      <th>Name</th>
    </tr>
    <tr>
      <td><code>boost::signals2::signal<void ()>*</code></td>
      <td>[[signal_updated_camera|Core#signal-triggered-by-camera-changes]]()</td>
    </tr>
    <tr>
      <td><code>boost::signals2::signal<void ()>*</code></td>
      <td>[[signal_updated_screen|Core#signal-triggered-when-the-opengls-screen-is-redrawn]]()</td>
    </tr>
    <tr>
      <td><code>boost::signals2::signal<void ()>*</code></td>
      <td>[[syncronize|Core#signal-triggered-when-the-opengls-screen-is-redrawn]](<code>Visualizer::Order object</code>)</td>
    </tr>
  </tbody>
</table>
<br/>

## Window management

### Window title

To change the window title (which appears at the bar in the top side of the window) use:
```c++
void set_window_title(const std::string title);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`std::string`] | **title** | The UTF-8 encoded window title. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Window size

This function changes the size of the window, use negative values to equalize window and monitor width or/and height. For full screen windows, the specified size becomes the new resolution of the window. The window is resized to fit the resolution of the set video mode.
```c++
void set_window_size(const int width, const int height);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const int`] | **width** | Size in pixels of the window. Use any negative value to set the window's width equal to the monitor's resolution. |
| [`const int`] | **height** | Size in pixels of the window. Use any negative value to set the window's height equal to the monitor's resolution. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Window position

Changes the window's position in screen, The origin of the coordinate system is at the top-left corner of the monitor.
```c++
void set_window_position(const int x, const int y);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const int`] | **x** | Position from the left side of the monitor in pixels. |
| [`const int`] | **y** | Position from the top side of the monitor in pixels |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Maximize window

Maximizes to fit all the monitor or resizes back the window to its defined width and height.
```c++
void maximize_window(const bool maximized = true);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const bool`] | **maximized** | Set this to `true` to maximize or `false` to restore the window size back to `width` and `height`. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Minimize window

Minimizes the window or resizes it back to its defined width and height.
```c++
void minimize_window(const bool minimized = true);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const bool`] | **minimized** | Set this to `true` to minimize or `false` to restore the window size back to `width` and `height`. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Full screen window

Makes the window full screen or resizes back the window to its defined width and height. **This will hide the title and launcher bar**.
```c++
void full_screen(const bool make_full = true);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const bool`] | **make_full** | Set this to `true` to make full screen or `false` to restore the window size back to `width` and `height`. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Redrawing the window's screen

Redraws the whole window's screen, if you have updated data that have not been drawn in screen you could call this function. **Note:* try to call this function only when is really needed because is a big performance consumer, a **better practice** is to draw every element separately.
```c++
void redraw_screen();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Restarting the screen viewport

This function restarts the screen viewport to its original aspect radio; defined when you defined the window's **width** and **height** or uses its pre-defined values.
```c++
void restart_viewport();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Giving time to OpenGL to draw into the screen

The next four functions are very useful and give the program enough time to redraw the screen, if you are using an infinite loop to execute your program, then, you will need to call `swap_buffers()` and one of other functions at least 30 times per second to have a fluid animation.

___

### Changing between framebuffers (OpenGL)

This function restarts the screen viewport to its original aspect radio; defined when you defined the window's **width** and **height** or uses its pre-defined values.
```c++
void swap_buffers();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Waiting for triggering events

Waits until an event is triggered (mouse, keyboard, etc). This will pause the program's execution until an event is triggered.
```c++
void wait_for_events();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Waiting for triggering events or until time runs out

Waits until an event is triggered (mouse, keyboard, etc) or until the timeout (in seconds) has passed. This will pause the program's execution until an event is triggered or the time is over.
```c++
void wait_for_events(const double timeout);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const double`] | **timeout** | Waiting time in seconds, use decimals for more precision. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Processing pending events

This function processes all pending events suchlike screen drawing without any waiting.
```c++
void process_pending_events();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Checking window's visibility

This function returns the window's visibility; `true` if is not minimized or `false` if is minimized.
```c++
void window_visibility();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`bool`] &nbsp; &middot; &nbsp; `true` if is not minimized or `false` if is minimized.


**Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Checking if window is closing

This function returns if the window is closing (which may not close the program execution), if you are utilizing an infinite loop, this function will be very useful to break that loop and also close the program.
```c++
void window_closing();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`bool`] &nbsp; &middot; &nbsp; Returns `true` if is closed/closing or `false` if is open.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

___

### Execute window

This is the main function; it will open a new window with predefined properties or properties defined by the user suchlike, width, height, title, etc. If `infinite_loop = true` then, it will maintain the window open until a close event is triggered.
```c++
int execute(const bool infinite_loop = true);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const bool`] | **infinite_loop** | if set to `true` it will maintain the window open until close event. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return the type of error if the window was not created properly; `EXIT_SUCCESS`, `GLFW_NOT_LOADED`, `WINDOW_NOT_LOADED`, `GLAD_NOT_LOADED` or `EXISTING_WINDOW`.
___

### Execute window with extra parameters

**Width** and **height** represent the window resolution, if `full_screen` is `true` then, your screen resolution will change, to have the native resolution of your system, set **width** and **height** to *zero*, also, if **width** and **height** is equal to *zero* and `full_screen` is `false` then, **width** and **height** will change to initial values: 1500 and 800 respectively.
```c++
int execute(const bool infinite_loop = true, const int width, const int height,
            const std::string title = "Torero", const bool full_screen = true,
            const bool maximized = false
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const bool`] | **infinite_loop** | if set to `true` it will maintain the window open until close event. |
| [`const int`] | **width** | Window's width in pixels. |
| [`const int`] | **height** | Window's height in pixels. |
| [`const std::string`] | **title** | The UTF-8 encoded window's title. |
| [`const bool`] | **full_screen** | if set to `true` it will make the window full screen. |
| [`const bool`] | **maximized** | if set to `true` it will maximize the window, ignored if `full_screen = true`. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return the type of error if the window was not created properly; `EXIT_SUCCESS`, `GLFW_NOT_LOADED`, `WINDOW_NOT_LOADED`, `GLAD_NOT_LOADED` or `EXISTING_WINDOW`.
___

### Maximum anisotropic filtering

This functions return the maximum anisotropic filtering than your computer could handle, it is very useful when defining your own textures.
```c++
int max_anisotropic_filtering();
```
 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const bool`] &nbsp; &middot; &nbsp; Returns the maximum anisotropic filtering value or 8.0f if is bigger.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
<br/><br/>
## Camera management

### Setting camera position

Changes the position of the camera, note that is only the location of the camera, the point that the camera is aiming will not be modified.
```c++
void camera_set_position(const float x = -12.0f, const float y = 0.0f, const float z = 5.0f);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const float`] | **x** | Position in meters in the X axis. |
| [`const float`] | **y** | Position in meters in the Y axis. |
| [`const float`] | **z** | Position in meters in the Z axis. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Setting camera target position

This specifies the point which the camera is looking.
```c++
void camera_set_target(const float x = 0.0f, const float y = 0.0f, const float z = 0.0f);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const float`] | **x** | Position in meters in the X axis. |
| [`const float`] | **y** | Position in meters in the Y axis. |
| [`const float`] | **z** | Position in meters in the Z axis. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Setting camera upwards direction

Changes the rotation of the camera, changes the upward side of the camera. You must introduce the coordinates of a **normalized** vector, this vector represents the camera orientation, by default is pointing up parallel to Y axis.
```c++
void camera_set_up(const float x = 0.0f, const float y = 0.0f, const float z = 1.0f);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const float`] | **x** | Position in meters in the X axis, must be normalized. |
| [`const float`] | **y** | Position in meters in the Y axis, must be normalized. |
| [`const float`] | **z** | Position in meters in the Z axis, must be normalized. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Rotating the camera

Multiplies the Camera position by a rotation matrix using euler angles (the center is the camera target's position), the angles are in **RADIANS**.
```c++
void camera_rotate(const float pitch = 0.0f, const float yaw = 0.0f, const float roll = 0.0f);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const float`] | **pitch** | Pitch angle in radians. |
| [`const float`] | **yaw** | Yaw angle in radians. |
| [`const float`] | **roll** | Roll angle in radians. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Translating the camera

Multiplies the Camera position by a translation matrix (the center is the camera target's position).
```c++
void camera_translate(const float x = 0.0f, const float y = 0.0f, const float z = 0.0f);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const float`] | **x** | Distance in X axis to translate. |
| [`const float`] | **y** | Distance in Y axis to translate. |
| [`const float`] | **z** | Distance in Z axis to translate. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Setting camera's zoom

This changes the scenary zoom, maximum = 0.05 : minimum = 15. The smaller the zoom factor is, the closer to the target the camera position becomes.
```c++
void camera_set_zoom(const float zoom = 1.0f);
```
 &nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`const float`] | **zoom** | Zoom factor, if `zoom = 0.05` then, the camera position **vector** is multiplied for 0.05 |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Change view to top view

Changes the view to **Top view**.
```c++
void camera_top_view();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Change view to isometric view

Changes the view to **Isometric view**.
```c++
void camera_isometric_view();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Obtaining the view transformation matrix

Returns the **view** transformation matrix, this matrix is calculated using **look at** matrix transformation with the camera as parameter.
```c++
const Algebraica::mat4f &camera_matrix_view();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::mat4f&`] &nbsp; &middot; &nbsp; Returns the 4x4 transformation matrix of the camera.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Obtaining the perspective transformation matrix

Returns the **perspective** transformation matrix, this matrix is calculated using **perspective** matrix transformation with window's width and height as parameters to get the aspect radio. A near plane with value `NEAR_PLANE`, far plane with value `FAR_PLANE` and field of view with value `FIELD_OF_VIEW`.
```c++
const Algebraica::mat4f &camera_matrix_perspective();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::mat4f&`] &nbsp; &middot; &nbsp; Returns the 4x4 view projection matrix (perspective view).

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Obtaining the multiplied matrix between perspective and view matrices

Returns the multiplied matrix between **perspective and view** transformation matrices.
```c++
const Algebraica::mat4f &camera_matrix_perspective_view();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::mat4f&`] &nbsp; &middot; &nbsp; Returns the resulting 4x4 matrix of the projection and camera matrices multiplication.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
 ___

### Obtaining the non-translated multiplied matrix between perspective and view matrices

Returns the **non-translated** multiplied matrix between **perspective and view** transformation matrices. **Note:* this matrix only contains the **rotations** of pv_matrix and **not translations**.
```c++
const Algebraica::mat4f &camera_matrix_static_perspective_view();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::mat4f&`] &nbsp; &middot; &nbsp; Returns the resulting 4x4 matrix of the projection and camera matrices multiplication WITHOUT translation (only rotation).

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Obtaining the camera position

This function returns a 3D vector with the camera position in X, Y and Z.
```c++
const Algebraica::vec3f &camera_position();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::vec3f&`] &nbsp; &middot; &nbsp; 3D vector width camera position.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
<br/>

## Scene's frame matrices

### Obtaining the "fixed frame" transformation matrix

This function returns the *address* to the **fixed frame** transformation matrix, its origins is the Latitude and Longitude 0° (see [[coordinate system|Coordinate-systems#fixed-frame]] for more information).
```c++
const Algebraica::mat4f *fixed_frame();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::mat4f *const`] &nbsp; &middot; &nbsp; Address to the **vehicle frame** transformation matrix.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Obtaining the "vehicle frame" transformation matrix

This function returns the *address* to the **vehicle frame** transformation matrix, its origins is at the center of the rear wheel axis (see [[coordinate system|Coordinate-systems#vehicle-frame]] for more information).
```c++
const Algebraica::mat4f *vehicle_frame();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::mat4f *const`] &nbsp; &middot; &nbsp; Address to the **vehicle frame** transformation matrix.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Obtaining the "navigation frame" transformation matrix

This function returns the *address* to the **navigation frame** transformation matrix, its origins is at the center of the rear wheel axis but it does NOT rotate (see [[coordinate system|Coordinate-systems#navigation-frame]] for more information).
```c++
const Algebraica::mat4f *navigation_frame();
```

 &nbsp; **Returns**<br/>
 &nbsp; &nbsp; [`const Algebraica::mat4f *const`] &nbsp; &middot; &nbsp; Address to the **navigation frame** transformation matrix.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___
<br/>

## Public signals

### Signal triggered by camera changes

This signal is triggered every time the camera is modified, for example: rotation, translation, zoom, etc. You can obtain the address to this signal by using the following function, to manage such connection is recommended to use `boost::signals2::connection` to connect or disconnect it from your own functions.
```c++
boost::signals2::signal<void ()> *signal_updated_camera();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Signal triggered when the OpenGL's screen is redrawn

This signal is triggered every time the OpenGL screen is redrawn; every time you see a change in the window's screen this signal will be triggered. You can obtain the address to this signal by using the following function, to manage such connection is recommended to use `boost::signals2::connection` to connect or disconnect it from your own functions.
```c++
boost::signals2::signal<void ()> *signal_updated_screen();
```

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___

### Sincronizing your code with custom signals

This functions returns a signal using the **enumerator** `Visualizer::Order`, use it to connect it to your own functions. This signal is triggered when the *class manager* with name equal to this **enumerator** is drawn in screen.
```c++
boost::signals2::signal<void ()> *signal_updated_camera();
```

&nbsp; **Arguments**

| Type | Name | Description |
| --- | --- | --- |
| [`enum Visualizer::Order`] | **object** | *Class manager* name. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
