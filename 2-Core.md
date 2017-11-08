### Table of contents

## 2.1 Introduction
The section called **core** is "a must to have" if you want to use any of the other sections. It creates a GUI window and handles all events, suchlike, mouse, keyboard and touch. Inside this class you will find a `Camera` object which you can handle and perform movements in the screen.

## 2.2 Window management

### 2.2.3 Window title
To change the window title (which appears at the bar in the top side of the window) use:
```c++
void set_window_title(const char *title);
```
 &nbsp; **Parameters**<br />
 &nbsp; &nbsp; [`const char*`] &nbsp; &nbsp; &nbsp; **title** &nbsp; &nbsp; &nbsp; The UTF-8 encoded window title.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.
___
Using standard string:
```c++
void set_window_title(const std::string title);
```
 &nbsp; **Parameters**<br />
 &nbsp; &nbsp; [`std::string`] &nbsp; &nbsp; &nbsp; **title** &nbsp; &nbsp; &nbsp; The UTF-8 encoded window title.

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.

### 2.2.4 Window size
This function changes the size of the window, use negative values to equalize window and monitor width or/and height. For full screen windows, the specified size becomes the new resolution of the window. The window is resized to fit the resolution of the set video mode.
```c++
void set_window_size(const int width, const int height);
```
 &nbsp; **Parameters**

| type | Name | Description |
| --- | --- | --- |
| `const int` | **width** | Size in pixels of the window. Use any negative value to set the window's width equal to the monitor's resolution. |
| `const int` | **height** | Size in pixels of the window. Use any negative value to set the window's height equal to the monitor's resolution. |

 &nbsp; **Errors**<br />
 &nbsp; &nbsp; This will return error if the window was not created properly.