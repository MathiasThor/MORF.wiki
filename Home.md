## Starting MORF
To control MORF you will first of all need to power op the onboard NUC-PC. To do this plug in the power jack into the NUC-PCand **AFTERWARDS** the battery to the power boards. Then press the black button and wait for the NUC-PC to power up. The NUC-PC is ready when you can see its wireless network called "morf-onepc". The password for this network is _morf1234_. 

The _dynamixel_ros_driver_ will start at boot, and make the joints stiff. **Please make sure that the CF/shoulder joints are in a horizontal configuration, as it in a vertical one will try to move into itself**. 

The _dynamixel_ros_driver_ will be publishing the following topics:
* joint_IDs
* joint_Positions
* joint_Velocities
* joint_Torques
* joint_ErrorStates

and subscribing to the following:
* multi_joint_commands
* joint_reboot

If you want to control the joints you can publish to the multi_joint_commands topic using the following format:
```{r, engine='bash', count_lines}
Float array: [ID_1, ID_1_DESIRED_POSITION_IN_RAD, ID_2 ID_2_DESIRED_POSITION_IN_RAD, ..., ID_N ID_N_DESIRED_POSITION_IN_RAD]
```
Note that the desired positions are in radians and that the sign of the position tells the motor which way to rotate.

## Connecting a joystick
It is also possible to connect a PS3 joystick to the NUC-PC. Just press the ps button on the joystick (you might need to press it multiple times). Once connected the joystick will vibrate and turn on a red led at 1 on top of it (It will take around 5-15s to connect). 

If that **does not** work, then ssh into the NUC-PC (ssh morf-one@192.168.0.1) and run the following while the joystick is connected to the NUC-PC via cable:
```{r, engine='bash', count_lines}
sudo sixpair
```
## Installing ansible for wireless controll
When your laptop is connected to the wireless network of the NUC-PC it is possible to use the following commands to wirelessly control the NUC-PC. These commands, first of all, requires you to have ansible installed:
```{r, engine='bash', count_lines}
sudo apt install ansible
```
the MORF playbook is placed in **/workspace/gorobots/utils/morfscripts/ansible/Playbook**. If you do not have goRobots, please follow the guide called ['5) Get GoRobots'](https://gitlab.com/ens_sdu/gorobots/wikis/VREP-Installation) (contact mathias@mmmi.sdu.dk to get access if you don't have). If you have done this, but still don't have the _morfscripts_ directory then do the following:

1. Configure a remote that points to the upstream repository in Git
```{r, engine='bash', count_lines}
git remote add upstream git@gitlab.com:ens_sdu/gorobots.git
```
2. Fetch the branches and their respective commits from the upstream repository
```{r, engine='bash', count_lines}
git fetch upstream
```
3. Check out your fork's local master branch.
```{r, engine='bash', count_lines}
git checkout master
```
4. Merge the changes from upstream/master into your local master branch
```{r, engine='bash', count_lines}
git merge upstream/master
```
5. Check for merge conflicts with (you may need to install meld)
```{r, engine='bash', count_lines}
meld .
```

**Note** if you get **an error** about missing premissions when running the commands in the next section, then run the following:
```{r, engine='bash', count_lines}
ssh-copy-id morf-one@192.168.0.1
```
## Commands for wireless controll
From inside the **Playbook** (_/gorobots/utils/morfscripts/ansible/Playbook_) directory, you can run the following commands.

### Start controller (runs your controller):
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_start.yml
```
**Note**: If you want to control the robot using a joystick, please connect it before executing this command. Otherwise stop and start the controller again.
### Stop controller:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_stop.yml
```
### Transfer controller to robot:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_transfer_controller.yml
```
### Start driver:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_start.yml
```
**Note**: This command is automatically executed at boot.
**Note**: This will make the joints stiff, so remember to put the legs in a horizontal porisiton before running this command.
### Stop driver:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_stop.yml
```
**Note**: This will loosen the joint, so make sure that robot will not get damaged if this command is executed.
### Transfer dynamixel driver (i.e. the driver) to the robot:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory  morf_update_dynamixel.yml
```
**Note**: You need to compile the driver afterwards using. See Compiling the dynamixel driver
### Compiling the dynamixel driver workspace
```{r, engine='bash', count_lines}
./compile_dynamixel.sh
```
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

## Support
Feel free to write me on mathias@mmmi.sdu.dk if you have any issues with this guide.

![bitmoji](https://render.bitstrips.com/v2/cpanel/c0c6b631-0229-4042-80f0-140dd391f73a-20ec22bc-5fe2-4596-aab9-58b8d5de5ce9-v1.png?transparent=1&palette=1&width=246)