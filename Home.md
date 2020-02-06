Welcome to the StraightforwardNeuralNetwork wiki!

# Straightforward Neural Network

## 4 Simples Steps

### 1. Dataset construction
```C++
vector<vector<float>> inputData;
vector<vector<float>> expectedOutput;

snn::StraightforwardData data(snn::regression, inputData, expectedOutput);
```
[see more details](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/1.-Dataset-construction)


### 2. Neural network creation
```C++
snn::StraightforwardNeuralNetwork neuralNetwork(784,  {AllToAll(100), AllToAll(10)});
```
[see more details](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/2.-Neural-Network)

### 3. Training
```C++
// The neural network trains up to 92% accuracy or 60 seconds or 100 epochs.
neuralNetwork.starTraning(data);
neuralNetwork.waitFor(60_s || 0.92_acc || 100_ep); 
neuralNetwork.stopTrainning(data);
```
[see more detail](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/3.-Training)

### 4. Use
```C++
int classNumber = neuralNetwork.computeCluster(data);
```
or
```C++
vector<float> output = neuralNetwork.computeOutput(data);
```
You can also see exemples:
* [Classification example](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/blob/master/examples/ClassificationExample.cpp)
* [Multiple classification example](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/blob/master/examples/MultipleClassificationExemple.cpp)
* [Regression example](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/blob/master/examples/RegressionExample.cpp)


[see more detail](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/4.-Use)