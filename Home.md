# Autonomous Dynamic Exploration : Motion Learning with Neural Fields

## Architecture Design

### Generate actions for Motor Babbling

[[images/gen_actions.png]]

### Exploration

[[images/pure_explore.png]]

### Exploitation

[[images/exploit_final.png]]

## Cedar 

### Loading the plugins

Before launching the cedar files, you have to load different plugins : 

[Ros Init Plugin](https://github.com/rouzinho/RosInitCedar)

[Iterative Boost](https://github.com/rouzinho/IterativeBoost)

[Encoder](https://github.com/rouzinho/EncoderDft)

[Motor Publisher](https://github.com/rouzinho/MotorCedarDFT)

[Ros Subscriber](https://github.com/rouzinho/RosSubCedar)

[Motor Action Field](https://github.com/rouzinho/MotorAction)

[Reward Peak](https://github.com/rouzinho/RewardPeak)

[Dynamic Matrix Slice](https://github.com/rouzinho/DynaMatrixSlice)

[Motion Detector](https://github.com/rouzinho/MotionDetector)
The motion detector is a simple python script, it has to be running on the computer running the robot. The script send Float64 over ROS.

### Running the architecture

Once all plugins are loaded, start the RosInit script (described inside the github). Open one of the architecture file (.json). Some of the parameters are changing everytime : 
- The projection from RewardPeak project on dimension 1 to the action/state field, the motor states project on dimension 0. The same issue happens with exploration and exploitation (most likely a bug).
- In order to not have an exception when running a SpaceToRate widget, you have to briefly start and stop the experiment (also most likely a bug).

After an exploration, you can simply save the memory trace by saving the serializable data (included in Cedar). You could after load it in the exploitation file.


Feel free to open an issue if something unexpected happen.
