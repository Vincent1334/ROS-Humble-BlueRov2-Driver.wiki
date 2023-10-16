Das Controller Node stellt die grundlegende verbindung zwischen unserem ROS Nodes und dem BlueRov dar.
Es werden hier alle Topics verwaltet, um den ROV zu steuern und Sensor daten abzufragen.

Damit der BlueRov auf deinen Code reagieren kann, muss dieses Node umbeding vorher gestartet sein. Daher packe es am besten als erstes in dein
launchfile.
Bedienung

# rostopic list

 - **/bluerov2/rc/pitch**       - `std_msgs/UInt16` ⚠️
 - **/bluerov2/rc/roll**        - `std_msgs/UInt16`
 - **/bluerov2/rc/throttle**    - `std_msgs/UInt16`
 - **/bluerov2/rc/yaw**         - `std_msgs/UInt16`
 - **/bluerov2/rc/forward**     - `std_msgs/UInt16`
 - **/bluerov2/rc/lateral**     - `std_msgs/UInt16`
 - **/bluerov2/rc/camera_pan**  - `std_msgs/UInt16` ⚠️
 - **/bluerov2/rc/camera_tilt** - `std_msgs/UInt16`
 - **/bluerov2/rc/lights**      - `std_msgs/UInt16`

> [!WARNING]  
> Die mit ⚠️ Markierten Topics funktionieren nur mit der BlueROV2 Heavy Configuration!



 