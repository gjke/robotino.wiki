## Training
The training process of a neural network involves several steps. First of all the training data has to be gathered.
The function block responsible for this is **writetrainingset.unit**. The Robotino View program which should be used is **gather_training_data.rvw2**.
***
A training  set is a text file with 2n+1 rows. In the first row the number n, the number of inputs and the number of outputs are specified. For example 100 18 3 for a training set with 100 data points, 18 inputs and 3 outputs.
The following 2n rows represent the data points (inputs and outputs in separate lines).
Examples of training sets can be found [here](https://github.com/gjke/robotino/tree/master/nn/tsets).
***
When the training set is ready it is time to create a test set, which can be used later in order to estimate the quality of the trained network. Typical data points have to be cut out from the training set and pasted into a separate file. This file should have the same format as the training set(usually much sorter 50-100 data points).
Examples of test sets can be found [here](https://github.com/gjke/robotino/tree/master/nn/tests).
***
Now a new neural network can be created trained and tested. There is a small console application for this.
Pull the .cpp [file](https://github.com/gjke/robotino/blob/master/nn/nn/main.cpp) and build a console application. You might need to attach the FANN library as described [here](https://github.com/gjke/robotino/wiki/New-Function-Block-for-RobotinoView-2-with-FANN). This program has 3 different modes:

1. **Training(1)**. You will be led through the whole process in the dialog mode. At the end a file with the network configuration is received.

2. **Testing(2)**. If you have a trained network you can test it in this mode. You will also be led through in the dialog mode.

3. **Custom(3)**. All the settings are adjusted directly in the code. Training and testing are done one after another.

Examples of network configuration files can be found [here](https://github.com/gjke/robotino/tree/master/nn/nets)

## Applying
The file with the network configurations created in the previous steps can now be used to control the robot.
The function block responsible for this is **nn.unit**. The Robotino View program which should be used is **nno.rvw2**. At the moment of writing it is unfortunately not possible to set the path to the configuration file over the function block gui(should be fixed at some point). So this path has to be set in the source code of the function block nn.