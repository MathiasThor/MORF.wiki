## Starting MORF
1. Plug in charged LiPo battery
2. Press black button and wait for the Intel NUC to power up (It is ready when the joint turn stiff)
3. Connect to the wireless network called _morfred-pc_ using the password: _morf1324_

## ROS nodes
At boot, the following hardware interfacing ROS node will be started at boot.

### dynamixel_ros_driver ROS node
**Publishing**
* joint_Positions _(positions of all joints in rad)_ 
* joint_Velocities _(angular velocity of all joints in rad/s)_
* joint_Torques _(torque of all joints in Nm)_
* joint_ErrorStates

**Subscribes to**
* multi_joint_commands _(see description below)_

**Description**:  
If you want to control the joints you can publish to the multi_joint_commands topic using the following format:
```{r, engine='bash', count_lines}
Float array: [ID_1, ID_1_DESIRED_POSITION_IN_RAD, ID_2 ID_2_DESIRED_POSITION_IN_RAD, ..., ID_N ID_N_DESIRED_POSITION_IN_RAD]
```
**Note** that the desired positions are in radians and that the sign of the position tells the motor which way to rotate.

### IMU ROS node 
**Publishes**
* Imu _(imu msgs)_
* Temperature _(temp msgs)_

**Note** the IMU sensor can be calibrated using the following command on MORF:

### blinkstick ROS node
**Subscribes to**
* set_all_led _(see description below)_
* set_seperate_led _(see description below)_

**Description**:  

## Installing Ansible for wireless control
Install Ansible
```{r, engine='bash', count_lines}
sudo apt install ansible
```
The MORF playbook is placed in _/workspace/gorobots/utils/morfscripts/ansible/Playbook_. 
If you do not have goRobots, please follow the guide called ['5) Get GoRobots'](https://gitlab.com/ens_sdu/gorobots/wikis/VREP-Installation) (contact mathias@mmmi.sdu.dk to get access if you don't have).

## Ansible commands
The following commands assume that you are located in the playbook directory _(/gorobots/utils/morfscripts/ansible/Playbook)_.

### Start locomotion controller:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_start.yml
```
**Description**:  
Runs the controller placed on MORF

### Stop locomotion controller:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_stop.yml
```
**Description**:  
Stops the controller placed on MORF

### Transfer controller to robot:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_transfer_controller.yml
```
**Description**:  
Transfers a compiled controller (binary file) from ?? on the host PC to ?? on MORF

### Start driver:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_start.yml
```
**Description**:  
Starts the ROS nodes for the hardware interface to the sensors and servos.  

**Note**: This command is automatically executed at boot.  
**Note**: This will make the joints stiff, so remember to put the legs in a sensible position before running this command.

### Stop driver:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_stop.yml
```
**Description**:  
Stops the ROS nodes for the hardware interface to the sensors and servos.  

**Note**: This will loosen the joint, so make sure that robot will not get damaged if this command is executed.

### Transfer drivers to the robot:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory  morf_update_dynamixel.yml
```
**Description**:  
Transfers ROS nodes soruce code from ?? on the host pc to ?? on MORF  

**Note**: You need to compile the driver afterwards using - see _Compiling the driver workspace on MORF_ below.

### Compiling the driver workspace on MORF
```{r, engine='bash', count_lines}
./compile_dynamixel.sh
```
**Description**:  
Combiles the catkin workspace in ?? on MORF

### Show raw log files:
To see raw log files on the robot first:
```{r, engine='bash', count_lines}
ssh morf-one@192.168.0.1
```
then cd to Service you want to see:
```{r, engine='bash', count_lines}
cd ros-dynamixel-driver
```
and finally Run tail command to follow file:
```{r, engine='bash', count_lines}
tail -f log/main/current
```
**Note**: If noting is suddenly not written to the file(current), the file might have rotated. Stop the tail command, and start it again to follow the new file.

## Plotting the feedback from the joints
If you want to see the feedback from the joints, that is published by the NUC-PC, you have to do the following.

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
In the same terminal, as you executed the above commands in on your laptop, you should now be able to visualize the joint-feedback using the following command:
```{r, engine='bash', count_lines}
rosrun rqt_plot rqt_plot
```
The above command will open a new window in which you can try to visualize the position of joint 11, by writing **/joint_positions/data[0]** in the _Topic_ field and pressing the _+ botton_.

## Connecting a joystick
It is possible to connect a PS3 or XBOX joystick to MORF. Just press the PS or XBOX button on the joystick when the NUC is booted and the joystick should connect automatically.

## Support
Feel free to write me on mathias@mmmi.sdu.dk if you have any issues with this guide.

![bitmoji](https://render.bitstrips.com/v2/cpanel/c0c6b631-0229-4042-80f0-140dd391f73a-20ec22bc-5fe2-4596-aab9-58b8d5de5ce9-v1.png?transparent=1&palette=1&width=246)