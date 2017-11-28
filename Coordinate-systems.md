[[images/coordinate_system.jpg|alt=Coordinate System]]
The visualizer uses three different coordinate systems, the axes differ from standard mathematical coordinate model because the **X axis** points to vehicle's forwards and **Y axis** points to the vehicle's leftwards.

## Vehicle frame
[[images/vehicle_frame.gif|alt=Vehicle frame]]<br/>
The vehicle coordinate system moves and rotates with the vehicle, the center is located at the middle of the rear tire's axis.
<br/><br/>
## Navigation frame
[[images/navigation_frame.gif|alt=Navigation frame]]<br/>
The Navigation coordinate system moves with the vehicle but **does not rotate**, the **X axis** is always pointing **east**, the center is located at the middle of the rear tire's axis.
<br/><br/>
## Fixed frame
[[images/fixed_frame.jpg|alt=Fixed frame]]
The Fixed coordinate system **does not move or rotate**, the **X axis** is always pointing **east**, the center is located at the **Latitude 0°** and **Longitude 0°**.
<br/><br/>
## Orientation angles
[[images/orientation_angles.gif|alt=Orientation angles]]<br/>
Euler angles are used in the orientation, the figure above shows the three different angles; **pitch**, **yaw** and **roll**. Note that the values are **Radians**.