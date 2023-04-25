To send orders to the robot, use the following topics:

### 1. Send joints configuration
To send a particular joint configuration use the following topic, with message type *sensor_msgs/JointState*:
```bash
/UR3_1/inputs/move_joints
```
Example of usage in Matlab:
```bash
rosinit
pub = rospublisher("/UR3_1/inputs/move_joints");
msg = rosmessage("sensor_msgs/JointState");
msg.Position = [pi/2,-pi/2,0,0,pi/2,0];
send(pub,msg)
```

### 2. Send cartesian pose
To send a particular cartesian pose use the following topic, with message type *std_msgs/Float64MultiArray*:
```bash
/UR3_1/inputs/move_pose
```
The pose is given by the following parameters:
* The position is given in meters with respect to the world frame. 
* The orientation is given in [axis-angle representation](https://www.universal-robots.com/articles/ur-articles/explanation-on-robot-orientation/#:~:text=In%20Universal%20Robots%2C%20the%20axis,by%20a%20certain%20angle%2C%20theta.&text=That%20is%20the%20reason%20why,rotation%20vector%20are%20not%20intuitive.). 

Example of usage in MatLab:
```bash
sub = rossubscriber("UR3_1/outputs/pose");
data = sub.LatestMessage.Data;
data2 = data;
% 10 mm of displacement in the x-axis;
data2(1) = data2(1)+0.01;
pub = rospublisher("/UR3_1/inputs/move_pose");
msg = rosmessage("std_msgs/Float64MultiArray");
msg.Data = data2;
send(pub,msg)
```

Example of usage in Terminal:
```bash
rostopic pub /UR3_1/inputs/move_pose std_msgs/Float64MultiArray 'data: [-0.329,-0.1123,0.3,0,0,-1.5708]'
```

### 3. Send joints speed
To send a particular joints speed use the following topic, with message type *sensor_msgs/JointState*:
```bash
/UR3_1/inputs/speed_joints
```

### 4. Send speed pose
To send a particular speed pose use the following topic, with message type *std_msgs/Float64MultiArray*:
```bash
/UR3_1/inputs/speed_pose
```