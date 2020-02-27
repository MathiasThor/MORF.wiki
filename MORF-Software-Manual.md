## Starting MORF
1. Plug in charged LiPo battery
2. Press the red power button and wait for the Intel NUC to turn on a green led
3. Press the black button and wait for the Intel NUC to boot (it is ready when the joint turn stiff)
4. Connect to the wireless network called _morf-redpc_ using the password: _morf1324_

## ROS nodes
At boot, the following hardware interfacing ROS node will be started at boot.

### dynamixel_ros_driver ROS node
**Publishing**
* joint_Positions _(positions of all joints in rad (float32 array))_ 
* joint_Velocities _(angular velocity of all joints in rad/s (float32 array))_
* joint_Torques _(torque of all joints in Nm (float32 array))_
* joint_ErrorStates _(Error states (int))_

**Subscribes to**
* multi_joint_commands _(desired position in rad (float32 array))_

**Description**:  
Use _multi_joint_commands_ to control the servos. The array should be arranged in the following format:  
```{r, engine='bash', count_lines}
Float array: [ID1, ID1_DESIRED_POS_RAD, ID2, ID2_DESIRED_POS_RAD, ... , IDn, IDn_DESIRED_POSITION_RAD]
```
**Note** that the desired positions are in radians and that the sign of the position tells the motor which way to rotate.

### imu_driver ROS node 
**Publishes**
* Imu _(quaternion orientation, angular vel, linear acc (imu msgs))_
* Euler _(euler orientation in x, y, z (vector3 msgs))_
* Temperature _(temperature as float (temp msgs))_

**Note** the IMU sensor can be calibrated using **bno055_calibration.py** placed in the _catkin/ros_bno055_driver/nodes_ directory.

### blinkstick_square_driver ROS node
**Subscribes to**
* set_all_led _(Set color as RGB (ColorRGBA msgs))_
* set_single_led _(Set color of led A as RGB (ColorRGBA msgs))_

**Description**:  
In the _set_all_led_ all LEDs are set accordingly to the **R**, **G**, ang **B** values (0-255). **A** is not used.  
In the _set_single_led_ the LED specified by **A** (0-7) is set accordingly to the **R**, **G**, ang **B** values (0-255)


## Installing Ansible for wireless control
Install Ansible
```{r, engine='bash', count_lines}
sudo apt install ansible
```
The MORF playbook is placed in _~/workspace/gorobots/utils/morfscripts/ansible/Playbook_. 
If you do not have goRobots, please follow the guide called ['5) Get GoRobots'](https://gitlab.com/ens_sdu/gorobots/wikis/VREP-Installation) (contact mathias@mmmi.sdu.dk to get access if you don't have).

## Ansible commands
The following commands assume that you are located in the playbook directory _(/gorobots/utils/morfscripts/ansible/Playbook)_.

**Note** if you get **an error** about missing premissions when running the commands in the next section, then run the following:
```{r, engine='bash', count_lines}
ssh-copy-id morf-one@192.168.0.1
```

### Start locomotion controller:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_start.yml
```
**Description**:  
Runs the controller binary placed on MORF

### Stop locomotion controller:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_stop.yml
```
**Description**:  
Stops the controller binary placed on MORF

### Update locomotion controller on MORF:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_transfer_controller.yml
```
**Description**:  
Transfers a compiled controller (binary file) from _~/workspace/gorobots/projects/morf/demo/real/catkin_ws/src/bin/morf_controller_real_ on the host PC to _~/workspace/gorobots-mthor/projects/morf/real/catkin_ws/src/morf_controller/bin_ on MORF

### Start hardware interfaces:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_start.yml
```
**Description**:  
Starts the ROS nodes for the hardware interfaces to the IMU, Dynamixel, and LED array.  

**Note**: This command is automatically executed at boot.  
**Note**: This will make the joints stiff, so remember to put the legs in a sensible position before running this command.

### Stop hardware interfaces:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_stop.yml
```
**Description**:  
Stops the ROS nodes for the hardware interfaces to the IMU, Dynamixel, and LED array.  

**Note**: This will loosen the joint, so make sure that robot will not get damaged if this command is executed.

### Update hardware interfaces on MORF:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory  morf_transfer_drivers.yml
```
**Description**:  
Transfers drivers/hardware interfaces (i.e., ROS nodes) for the IMU, Dynamixel, and LED array from _~/catkin_ws/src/*_ on the host pc to _~/catkin_ws/src/*_ on MORF  

**Note**: You need to compile the nodes afterward - see _Compiling the driver workspace on MORF_ below.

### Compiling the hardware interfaces workspace on MORF
```{r, engine='bash', count_lines}
./compile_drivers.sh
```
**Description**:  
Combiles the catkin workspace in _~/catkin_ws/_ on MORF

## Running controller on external PC
Start by connecting to MORF with ssh:
```{r, engine='bash', count_lines}
ssh morf-one@192.168.0.1
```
then write the following in the MORF-Terminal:
```{r, engine='bash', count_lines}
export ROS_IP=192.168.0.1
export ROS_MASTER_URI=http://192.168.0.1:11311
```
then open a new terminal on your laptop and write the following:
```{r, engine='bash', count_lines}
export ROS_IP=[IP OF THE wlo#] -- Can be found with $ ifconfig
export ROS_MASTER_URI=http://192.168.0.1:11311
```

## Plotting the feedback from the joints
The following lets you see the sensory feedback in a graph.

Start by connecting to MORF with ssh:
```{r, engine='bash', count_lines}
ssh morf-one@192.168.0.1
```
then write the following in the MORF-Terminal:
```{r, engine='bash', count_lines}
export ROS_IP=192.168.0.1
export ROS_MASTER_URI=http://192.168.0.1:11311
```
then open a new terminal on your laptop and write the following:
```{r, engine='bash', count_lines}
export ROS_IP=0.0.0.0
export ROS_MASTER_URI=http://192.168.0.1:11311
```
In the same terminal, as you executed the above commands in on your laptop, run:
```{r, engine='bash', count_lines}
rosrun rqt_plot rqt_plot
```
To e.g. visualize joint position 0 write **/joint_positions/data[0]** in the _Topic_ field and pressing the _+ botton_.

## Connecting a joystick
It is possible to connect a PS3 or XBOX joystick to MORF. Just press the PS or XBOX button on the joystick when the NUC is booted and the joystick should connect automatically.

## Support
Feel free to write me on mathias@mmmi.sdu.dk if you have any issues with this guide.

![bitmoji](https://render.bitstrips.com/v2/cpanel/c0c6b631-0229-4042-80f0-140dd391f73a-20ec22bc-5fe2-4596-aab9-58b8d5de5ce9-v1.png?transparent=1&palette=1&width=246)