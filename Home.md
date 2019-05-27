Welcome to the StraightforwardNeuralNetwork wiki!

# Straightforward Neural Network

## 4 Simples Steps

### 1. Dataset construction
```C++
vector<vector<float>> inputData;
vector<vector<float>> expectedOutput;

snn::StraightforwardData data(snn::regression, inputData, expectedOutput);
```
[see more details](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/1.-Dataset)


### 2. Neural network creation
```C++
snn::StraightforwardNeuralNetwork neuralNetwork({784, 100, 10});
```
[see more details](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/2.-Neural-Network)

### 3. Training
```C++
neuralNetwork.trainingStart(data);
this_thread::sleep_for(10m); 
```
[see more detail](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/3.-Training)

### 3. Use
```C++
neuralNetwork.trainingStart(data);
this_thread::sleep_for(10m); 
```
[see more detail](https://github.com/MatthieuHernandez/StraightforwardNeuralNetwork/wiki/4.-Use)