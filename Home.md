Welcome to the StraightforwardNeuralNetwork wiki!

# Straightforward Neural Network

## 4 Simples Steps

### 1. Dataset construction
```C++
vector<vector<float>> inputData;
vector<vector<float>> expectedOutput;

snn::DataForRegression data(inputData, expectedOutput);
```
Encapsulate the data in a Data object according to the type of problem, regression, classification, etc.

[see more details](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/1.-Dataset-construction)


### 2. Neural network creation
```C++
StraightforwardNeuralNetwork neuralNetwork({
        Input(784),
        FullyConnected(150, sigmoid),
        FullyConnected(70, sigmoid),
        FullyConnected(10, sigmoid)
    });
```
or
```C++
traightforwardNeuralNetwork neuralNetwork({
        Input(28, 28, 1),
        Convolution(1, 5, ReLu),
        FullyConnected(70, tanh),
        FullyConnected(10, sigmoid)
        });
```
Create your neural network by choosing the appropriate architecture for the data.

[see more details](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/2.-Neural-Network)

### 3. Training
```C++
// The neural network trains up to 92% accuracy or 60 seconds or 100 epochs.
neuralNetwork.starTraning(data);
neuralNetwork.waitFor(60_s || 0.92_acc || 100_ep); 
neuralNetwork.stopTrainning(data);
```
Train the neural networks for the desired duration.

[see more detail](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/3.-Training)

### 4. Use
```C++
int classNumber = neuralNetwork.computeCluster(data);
```
or
```C++
vector<float> output = neuralNetwork.computeOutput(data);
```
Use your neural networks to predict new data.

[see more detail](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/4.-Use)

You can also see exemples:
* [Classification example](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/blob/master/examples/ClassificationExample.cpp)
* [Multiple classification example](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/blob/master/examples/MultipleClassificationExemple.cpp)
* [Regression example](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/blob/master/examples/RegressionExample.cpp)