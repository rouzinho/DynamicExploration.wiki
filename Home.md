# Autonomous Dynamic Exploration : Motion Learning with Neural Fields

## Architecture Design

### Exploration with Actions Generation

[[images/explore_complete.png]]

### Exploitation

[[images/exploit.png]]

## Cedar

### Loading the plugins

Before launching the cedar files, you have to load different plugins :

[Ros Init Plugin](https://github.com/rouzinho/RosInitCedar)

[Slow Boost](https://github.com/rouzinho/SlowBoost.git)

[Encoder](https://github.com/rouzinho/EncoderDft)

[Motor](https://github.com/rouzinho/Motor.git)

[Ros Subscriber](https://github.com/rouzinho/RosSubCedar)

[Reward Peak](https://github.com/rouzinho/RewardPeak)

[Motion Detector](https://github.com/rouzinho/MotionDetector)
The motion detector is a simple python script, it has to be running on the computer running the robot. The script send Float64 over ROS.

### Running the architecture

<<<<<<< HEAD
Once all plugins are loaded, start the RosInit script (described inside the github). Open one of the architecture file (.json). Some of the parameters are changing everytime :
=======
The complete set of parameters can be found within the architecture files. Just click on any widget to check them.

Once all plugins are loaded, start the RosInit script (described inside the github). Open one of the architecture file (.json). The 2D to 1D projections of the parameters are changing sometime : 
>>>>>>> 1aa12610276e08a0dae9ae337e60543ac518eab0
- The projection from RewardPeak project on dimension 1 to the action/state field, the motor states project on dimension 0. The same issue happens with exploration and exploitation (most likely a bug).


After an exploration, you can simply save the memory trace by saving the serializable data (included in Cedar). You could after load it in the exploitation file.


Feel free to open an issue if something unexpected happen.
