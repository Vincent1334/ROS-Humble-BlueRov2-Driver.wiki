# BlueROV2 Simulator 🚤

## Download 📥

- [Windows](https://github.com/bluerobotics/bluesim/releases/download/latest/bluesim-windows.zip)
- [Mac](https://github.com/bluerobotics/bluesim/releases/download/latest/bluesim-mac.zip)
- [Linux](https://github.com/bluerobotics/bluesim/releases/download/latest/bluesim-linux.zip)
- [Web (Works better on Firefox)](https://github.com/bluerobotics/bluesim/releases/download/latest/bluesim-web.zip)

## Usage 🕹️

1. Install SITL
2. Open QGroundControl.
2. Set up a new communication link at TCP 127.0.0.1, port 5760.
3. Launch BlueSim.
4. Choose BlueRov2 Heavy.
5. Connect the new link in QGC.
6. Drive around using the gamepad as if controlling a real BlueRov2.

## SITL Setup Step-by-Step Guide 🛠️

### 1. Install Required Packages 📦

Linux/Ubuntu users can install the packages with `apt`:

```bash
sudo apt-get update
sudo apt-get install git
sudo apt-get install gitk git-gui
```

### 2. Clone the ArduPilot Repository 🐙

Clone the ArduPilot repository and navigate to the directory:

```bash
git clone https://github.com/ArduPilot/ardupilot.git
cd ardupilot
```

### 3. Install Dependencies 🔧

Run the installation script for dependencies and reload your profile:

```bash
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
```

### 4. Start SITL 🚀

Start SITL with console and map options. All required classes are compiled, which takes some time.

```bash
sim_vehicle.py --console --map -w
```

### 5. Stop the Program 🛑

After the simulator has started, you can stop the program.
SITL is then set up successfully

## Before opening Bluesim (it launches its own SITL instance), run:

```bash
sim_vehicle.py -j6 -L RATBeach -v ArduSub -f vectored_6dof JSON --out=udpout:0.0.0.0:14550
```

# External Levels

External levels can be loaded by placing a .pck file in the "levels" folder at the same level as the simulator executable (the folder is created at first run if it does not exist).

The pck file must have a `custom_level.tscn` scene, which will be loaded in runtime and added as a child to `baselevel.tscn`, which contains the ROV, water, sky, and other basic functionality.
The root node at "custom_level.tscn" should preferably be a spatial node with all your custom 3D scene within it.

## Sunken Ship Level

![image](https://user-images.githubusercontent.com/4013804/104868028-09e92800-5921-11eb-9b51-67f947707725.png)
A sample level with a sunken ship can be downloaded [here](https://drive.google.com/file/d/1WH4l-l8qXnWUa5BHHtIDgaU-UnMEJ2H_/view?usp=share_link).
