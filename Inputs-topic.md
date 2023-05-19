To send orders to the robot, use the following topics:

To send a particular configuration or speed use the  topic:
```bash
/ur_hardware_interface/script_command
```
## 1. Send configuration
### Joint configuration
Use the command
```bash
movej(joint position,joint acceleration ,joint speed,time,0)

```
Example of usage in Terminal:
```bash
rostopic pub /ur_hardware_interface/script_command std_msgs/String "movej([-1.68,-2.04,1.44,5.85,-0.33,3.84],1,1,0,0)"
```

### Pose configuration
Use the command
```bash
movel(target pose,tool acceleration ,tool speed,time,0)

```
Example of usage in Terminal:
```bash
rostopic pub /ur_hardware_interface/script_command std_msgs/String "movel([0.2,0.3,0.5,0,0,3.14],1,1,0,0)"
```
#### Increment the actual position of the tcp
```bash
rostopic pub /ur_hardware_interface/script_command std_msgs/String "movel(pose_trans(get_actual_tcp_pose(),p[-0.05,0,0,0,0,0]))"
```

## 2. Send speed
### Joint speed
Use the command
```bash
speedj(joint speeds,joint acceleration,time)

```
Example of usage in Terminal:
```bash
rostopic pub /ur_hardware_interface/script_command std_msgs/String "speedj([0.2,0.3,0.1,0.05,0,0], 0.5, 0.5)"
```

### Pose speed
Use the command
```bash
speedl(tool speed,tool acceleration ,time)
```
Example of usage in Terminal:
```bash
rostopic pub /ur_hardware_interface/script_command std_msgs/String "speedl([0.5,0.4,0.0,0.,1.57,0,0], 0.5, 0.5)"
```

## 3. Send configuration of the TCP
Use the command
```bash
set_tcp(pose)
```