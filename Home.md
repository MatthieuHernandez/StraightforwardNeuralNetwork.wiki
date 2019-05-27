Welcome to the StraightforwardNeuralNetwork wiki!

# Straightforward Neural Network

## 3 simples Steps

### 1) Build the dataset
```C++
vector<vector<float>> inputData;
vector<vector<float>> expectedOutput;

snn::StraightforwardData data(snn::regression, inputData, expectedOutput);
```
see more detail

### 2) Create the neural network
```C++
snn::StraightforwardNeuralNetwork neuralNetwork({784, 100, 10});
```
see more detail

### 3) Train the neural network on the dataset
```C++
neuralNetwork.trainingStart(data);
this_thread::sleep_for(10m); 
```
see more detail