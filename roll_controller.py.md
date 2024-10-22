# 🎛️ Roll Controller Node

## Overview
The `roll_controller` Node is designed to control the roll angle of the BlueROV2 underwater vehicle. Using a PID controller, it adjusts the PWM values to maintain the desired roll.

## ✅ Prerequisites 
Before using the Roll Controller Node, ensure the following:

- The BlueROV2 [Controller](https://github.com/Vincent1334/ROS-Humble-BlueRov2-Driver/wiki/Controller) Node is running.

## 👨🏼‍💻 Node Parameters 

The Roll Controller Node accepts the following parameters:

- **roll_desired**: Desired roll setpoint (default: 0 **degrees**)
- **pwm_max**: Maximum PWM value (default: 1750 **pwm**)
- **pwm_neutral**: Neutral PWM value (default: 1500 **pwm**)
- **kp**: Proportional gain constant (default: 200)
- **kd**: Derivative gain constant (default: 50)
- **enable**: Enable/disable the roll controller (default: True)

These parameters can be adjusted in the launch file or using dynamic reconfigure.

## 📜 Input Topics 

The Roll Controller Node subscribes to the following topics:

- **/bluerov2/attitude**: Attitude data (Roll, Pitch, Yaw) - `bluerov2_interfaces/Attitude`
- **/settings/roll/set_roll**: Set the desired roll - `std_msgs/UInt16`
- **/settings/roll/set_pid**: Set PID parameters - `bluerov2_interfaces/PID`
- **/settings/roll/set_enable**: Enable/disable the roll controller - `std_msgs/Bool`

## 📜 Output Topics 

The Roll Controller Node publishes the following topics:

- **/bluerov2/rc/roll**: PWM signal for roll control - `std_msgs/UInt16`
- **/settings/roll/status**: Roll controller status - `std_msgs/String`

### Understanding the `/settings/roll/status` Topic

The `/settings/roll/status` topic provides real-time status information about the Roll Controller Node. This information is published as a JSON-formatted string and includes key details about the current state of the roll controller. Here's an example of the JSON structure:

```json
{
  "type": "roll_controller",
  "enable": true,
  "kp": 200,
  "kd": 50,
  "pwm_max": 1750,
  "pwm_neutral": 1500,
  "roll_desired": 0
}
```
> [!WARNING]  
> This topic is read-only.

## ⚠️ Important Note 

The Roll Controller Node **requires** the BlueROV2 Controller Node to be running. Make sure that the BlueROV2 Controller Node is started before using the Roll Controller Node.

## ⚒️ Example Usage 

1. Set the desired roll:
    ```bash
    ros2 topic pub /settings/roll/set_roll std_msgs/UInt16 "data: 10"
    ```

2. Adjust PID parameters:
    ```bash
    ros2 topic pub /settings/roll/set_pid bluerov2_interfaces/PID "{kp: 250, kd: 60, pwm_max: 1800}"
    ```

3. Enable/disable the roll controller:
    ```bash
    ros2 topic pub /settings/roll/set_enable std_msgs/Bool "data: true"
    ```

Feel free to experiment with different parameters to achieve optimal roll control for your BlueROV2 underwater vehicle! 🎛️⚙️