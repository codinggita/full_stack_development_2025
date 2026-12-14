# PyTorch Fundamentals and Neural Network Implementation
 
## 1. Introduction to PyTorch
 
### 1.1 What is PyTorch?
 
**PyTorch is an open-source deep learning framework used to build, train, and implement neural networks.**
 
It provides tools to:
 
- Create and manipulate tensors.
- Perform mathematical operations.
- Implement neural network layers.
- Apply activation functions.
- Calculate gradients automatically.
- Train deep learning models.
 
In our previous practicals, we implemented neural network operations using NumPy. Now, we will learn how to perform similar operations using PyTorch.
 
### 1.2 Why do we need PyTorch?
 
Consider a neural network with:
 
- 2 input features.
- 3 neurons in the hidden layer.
- 1 output neuron.
 
Using NumPy, we manually calculate:
 
1. Weighted sum.
2. Addition of bias.
3. Activation function.
4. Output of the hidden layer.
5. Output of the final layer.
 
PyTorch provides tools to perform these operations more efficiently. It also supports GPU computation and automatic gradient calculation, which become important when training larger neural networks.
 
### 1.3 NumPy vs PyTorch
 
| Feature | NumPy | PyTorch |
| --- | --- | --- |
| Data structure | ndarray | Tensor |
| Mathematical operations | Yes | Yes |
| Multidimensional data | Yes | Yes |
| GPU computation | Not natively | Yes |
| Automatic differentiation | No built-in support | Yes |
| Deep learning operations | Must be implemented manually | Provides dedicated tools |
 
**Important:** NumPy arrays can also store multidimensional data. PyTorch tensors are not useful simply because they have rows and columns. Their major advantage is that they integrate mathematical operations with GPU computation and automatic differentiation.
 
## 2. Installing and Importing PyTorch
 
### 2.1 Installation
 
Run the following command in the terminal:
 
```bash
pip install torch
```
 
If you are using Google Colab, PyTorch is generally already installed.
 
### 2.2 Importing PyTorch
 
```python
import torch
```
 
We can check the installed version:
 
```python
print(torch.__version__)
```
 
**Explanation:**
 
- `import torch` imports the PyTorch library.
- `torch.__version__` displays the installed version.
 
## 3. Understanding Tensors
 
### 3.1 What is a Tensor?
 
**A tensor is a multidimensional data structure used by PyTorch to store and process numerical data.**
 
In simple terms, a tensor is the main data structure used in PyTorch.
 
We use tensors to represent:
 
- Input data.
- Weights.
- Biases.
- Intermediate calculations.
- Neural network outputs.
 
For example, when we provide patient information to a neural network, the input features can be stored in a tensor.
 
```python
import torch
 
patient_data = torch.tensor([45, 70, 120])
 
print(patient_data)
```
 
Output:
 
```text
tensor([ 45,  70, 120])
```
 
Here, the tensor contains three values representing example patient features.
 
### 3.2 Types of Tensors Based on Dimensions
 
Tensors can have different numbers of dimensions.
 
#### A. Scalar (0-D Tensor)
 
A scalar contains only one numerical value.
 
```python
import torch
 
temperature = torch.tensor(37.5)
 
print(temperature)
print(temperature.ndim)
```
 
Output:
 
```text
tensor(37.5000)
0
```
 
`ndim` tells us the number of dimensions.
 
#### B. Vector (1-D Tensor)
 
A vector contains multiple values in a single dimension.
 
```python
patient_data = torch.tensor([45, 70, 120])
 
print(patient_data)
print(patient_data.ndim)
```
 
Output:
 
```text
tensor([ 45,  70, 120])
1
```
 
This tensor has three elements but only one dimension.
 
#### C. Matrix (2-D Tensor)
 
A matrix contains rows and columns.
 
```python
patient_data = torch.tensor([
    [45, 70, 120],
    [50, 65, 130],
    [35, 80, 110]
])
 
print(patient_data)
print(patient_data.ndim)
```
 
Output:
 
```text
tensor([[ 45,  70, 120],
        [ 50,  65, 130],
        [ 35,  80, 110]])
2
```
 
Here:
 
- 3 rows represent 3 patients.
- 3 columns represent 3 features.
 
#### D. 3-D Tensor
 
A 3-D tensor contains multiple 2-D matrices.
 
```python
patient_data = torch.tensor([
    [
        [45, 70],
        [50, 65]
    ],
    [
        [35, 80],
        [40, 75]
    ]
])
 
print(patient_data)
print(patient_data.ndim)
print(patient_data.shape)
```
 
Output:
 
```text
tensor([[[45, 70],
         [50, 65]],
 
        [[35, 80],
         [40, 75]]])
 
3
torch.Size([2, 2, 2])
```
 
The shape `(2, 2, 2)` means:
 
- 2 groups.
- 2 rows in each group.
- 2 columns in each row.
 
The number of dimensions tells us how many axes a tensor has. Shape tells us how many elements are present along each axis.
 
### 3.3 Creating Tensors in PyTorch
 
PyTorch provides different functions to create tensors.
 
#### A. Using `torch.tensor()`
 
We use `torch.tensor()` to create a tensor from existing Python data.
 
```python
patient_data = torch.tensor([45, 70, 120])
 
print(patient_data)
```
 
#### B. Using `torch.zeros()`
 
Creates a tensor filled with zeros.
 
```python
weights = torch.zeros(3)
 
print(weights)
```
 
Output:
 
```text
tensor([0., 0., 0.])
```
 
We can also create a 2-D tensor:
 
```python
weights = torch.zeros(2, 3)
 
print(weights)
```
 
Output:
 
```text
tensor([[0., 0., 0.],
        [0., 0., 0.]])
```
 
This creates 2 rows and 3 columns.
 
#### C. Using `torch.ones()`
 
Creates a tensor filled with ones.
 
```python
bias = torch.ones(3)
 
print(bias)
```
 
Output:
 
```text
tensor([1., 1., 1.])
```
 
#### D. Using `torch.rand()`
 
Creates a tensor containing random values between 0 and 1.
 
```python
weights = torch.rand(2, 3)
 
print(weights)
```
 
The values will be different when the code runs again unless a random seed is fixed.
 
**Why do neural networks use random weights?**
 
At the beginning of training, a neural network needs initial weight values. Random initialization is one common way to initialize these weights.
 
#### E. Using `torch.arange()`
 
Creates a sequence of values.
 
```python
values = torch.arange(1, 6)
 
print(values)
```
 
Output:
 
```text
tensor([1, 2, 3, 4, 5])
```
 
The ending value is excluded.
 
### 3.4 Understanding Tensor Properties
 
PyTorch provides several properties and methods to understand a tensor.
 
```python
patient_data = torch.tensor([
    [45, 70, 120],
    [50, 65, 130]
], dtype=torch.float32)
 
print("Shape:", patient_data.shape)
print("Dimensions:", patient_data.ndim)
print("Data Type:", patient_data.dtype)
print("Total Elements:", patient_data.numel())
print("Device:", patient_data.device)
```
 
Explanation:
 
| Property | Purpose |
| --- | --- |
| `.shape` | Returns the size of each dimension |
| `.ndim` | Returns the number of dimensions |
| `.dtype` | Returns the data type |
| `.numel()` | Returns the total number of elements |
| `.device` | Shows whether the tensor is stored on CPU or GPU |
 
#### What is `dtype`?
 
`dtype` represents the data type of values stored in a tensor.
 
Common data types:
 
| Data Type | Meaning |
| --- | --- |
| `torch.float32` | 32-bit floating-point numbers |
| `torch.float64` | 64-bit floating-point numbers |
| `torch.int32` | 32-bit integers |
| `torch.int64` | 64-bit integers |
| `torch.bool` | Boolean values |
 
#### Why do we use `float32` in Deep Learning?
 
Neural network calculations involve weights, biases, and activation functions. These calculations commonly require decimal values.
 
For example:
 
```python
weights = torch.tensor([0.2, 0.4, 0.6])
 
print(weights.dtype)
```
 
Output:
 
```text
torch.float32
```
 
PyTorch commonly creates floating-point tensors using `float32` by default when decimal values are provided.
 
We can explicitly specify the data type:
 
```python
weights = torch.tensor(
    [0.2, 0.4, 0.6],
    dtype=torch.float32
)
```
 
## 4. Accessing Tensor Elements
 
Just like NumPy arrays, we can access tensor elements using indexing and slicing.
 
### 4.1 Indexing
 
```python
patient_data = torch.tensor([45, 70, 120])
 
print(patient_data[0])
print(patient_data[1])
print(patient_data[2])
```
 
Output:
 
```text
tensor(45)
tensor(70)
tensor(120)
```
 
Indexing starts from zero.
 
### 4.2 Slicing
 
```python
patient_data = torch.tensor([45, 70, 120, 140, 160])
 
print(patient_data[1:4])
```
 
Output:
 
```text
tensor([ 70, 120, 140])
```
 
The starting index is included, but the ending index is excluded.
 
### 4.3 Accessing Elements in a 2-D Tensor
 
```python
patient_data = torch.tensor([
    [45, 70, 120],
    [50, 65, 130],
    [35, 80, 110]
])
 
print(patient_data[0])
print(patient_data[0, 1])
print(patient_data[:, 0])
```
 
Output:
 
```text
tensor([ 45,  70, 120])
tensor(70)
tensor([45, 50, 35])
```
 
Explanation:
 
- `patient_data[0]` selects the first row.
- `patient_data[0, 1]` selects the element in the first row and second column.
- `patient_data[:, 0]` selects all rows from the first column.
 
## 5. Mathematical Operations on Tensors
 
Neural networks perform many mathematical operations. These operations are used to calculate weighted sums, apply activation functions, and generate predictions.
 
### 5.1 Addition
 
```python
weights = torch.tensor([0.2, 0.4, 0.6])
bias = torch.tensor([0.1, 0.2, 0.3])
 
result = weights + bias
 
print(result)
```
 
Output:
 
```text
tensor([0.3000, 0.6000, 0.9000])
```
 
### 5.2 Subtraction
 
```python
first_tensor = torch.tensor([10, 20, 30])
second_tensor = torch.tensor([2, 5, 10])
 
result = first_tensor - second_tensor
 
print(result)
```
 
Output:
 
```text
tensor([ 8, 15, 20])
```
 
### 5.3 Multiplication
 
```python
weights = torch.tensor([0.2, 0.4, 0.6])
inputs = torch.tensor([5.0, 10.0, 15.0])
 
result = weights * inputs
 
print(result)
```
 
Output:
 
```text
tensor([ 1.,  4.,  9.])
```
 
This performs element-wise multiplication.
 
### 5.4 Division
 
```python
first_tensor = torch.tensor([10.0, 20.0, 30.0])
second_tensor = torch.tensor([2.0, 4.0, 5.0])
 
result = first_tensor / second_tensor
 
print(result)
```
 
Output:
 
```text
tensor([5., 5., 6.])
```
 
### 5.5 Exponential Function
 
The exponential function is especially important when implementing the Sigmoid activation function.
 
```python
values = torch.tensor([1.0, 2.0, 3.0])
 
result = torch.exp(values)
 
print(result)
```
 
Output is approximately:
 
```text
tensor([ 2.7183,  7.3891, 20.0855])
```
 
`torch.exp()` calculates $e^x$ for every element.
 
We will use this function when implementing Sigmoid.
 
## 6. Matrix Multiplication in PyTorch
 
Matrix multiplication is one of the most important operations in a neural network.
 
Before understanding the code, recall how a neuron calculates its weighted sum.
 
$$
Z = XW + b
$$
 
Where:
 
- $X$ = Input values.
- $W$ = Weights.
- $b$ = Bias.
- $Z$ = Weighted sum.
 
### 6.1 Using `torch.matmul()`
 
Consider two tensors:
 
```python
input_data = torch.tensor([5.0, 80.0])
 
weights = torch.tensor([
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
])
 
result = torch.matmul(input_data, weights)
 
print(result)
```
 
Output:
 
```text
tensor([25.0000, 50.0000, 58.5000])
```
 
#### Understanding the calculation
 
We have:
 
```text
Input:
[5, 80]
```
 
And:
 
```text
Weights:
[
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
]
```
 
For the first neuron:
 
$$
(5 \times 0.2) + (80 \times 0.3) = 25
$$
 
For the second neuron:
 
$$
(5 \times 0.4) + (80 \times 0.6) = 50
$$
 
For the third neuron:
 
$$
(5 \times 0.5) + (80 \times 0.7) = 58.5
$$
 
Therefore:
 
```text
tensor([25.0000, 50.0000, 58.5000])
```
 
This is the weighted sum for three neurons before adding their biases.
 
### 6.2 Adding Bias
 
```python
input_data = torch.tensor([5.0, 80.0])
 
weights = torch.tensor([
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
])
 
bias = torch.tensor([0.1, 0.2, 0.3])
 
weighted_sum = torch.matmul(input_data, weights)
 
result = weighted_sum + bias
 
print(result)
```
 
Output:
 
```text
tensor([25.1000, 50.2000, 58.8000])
```
 
This is exactly the same calculation we previously performed using NumPy.
 
## 7. Understanding Broadcasting
 
**Broadcasting is a mechanism that allows PyTorch to perform operations between tensors of different shapes when their dimensions are compatible.**
 
Consider:
 
```python
weights = torch.tensor([0.2, 0.4, 0.6])
 
bias = torch.tensor(0.1)
 
result = weights + bias
 
print(result)
```
 
Output:
 
```text
tensor([0.3000, 0.5000, 0.7000])
```
 
Here:
 
- `weights` contains three values.
- `bias` contains one value.
- PyTorch automatically applies the scalar bias to each element.
 
Conceptually:
 
```text
Weights: [0.2, 0.4, 0.6]
 
Bias:       0.1
 
Result:  [0.3, 0.5, 0.7]
```
 
This is broadcasting.
 
It is useful in neural networks when adding biases to the outputs of multiple neurons.
 
## 8. Changing Tensor Shapes
 
In Deep Learning, the shape of input data must match the mathematical operations we want to perform.
 
PyTorch provides methods to change tensor shapes.
 
### 8.1 `reshape()`
 
`reshape()` changes the shape of a tensor without changing its underlying sequence of values.
 
```python
data = torch.tensor([1, 2, 3, 4, 5, 6])
 
reshaped_data = data.reshape(2, 3)
 
print(reshaped_data)
```
 
Output:
 
```text
tensor([[1, 2, 3],
        [4, 5, 6]])
```
 
The original tensor contains six elements.
 
We changed its shape from:
 
```text
[6]
```
 
To:
 
```text
[2, 3]
```
 
The total number of elements remains the same.
 
### 8.2 `unsqueeze()`
 
`unsqueeze()` adds a new dimension to a tensor.
 
```python
input_data = torch.tensor([5.0, 80.0])
 
print(input_data.shape)
 
input_data = input_data.unsqueeze(0)
 
print(input_data)
print(input_data.shape)
```
 
Output:
 
```text
torch.Size([2])
 
tensor([[ 5., 80.]])
 
torch.Size([1, 2])
```
 
Before `unsqueeze(0)`:
 
```text
[5, 80]
```
 
Shape:
 
```text
(2,)
```
 
After `unsqueeze(0)`:
 
```text
[[5, 80]]
```
 
Shape:
 
```text
(1, 2)
```
 
We added a new dimension at position zero.
 
### 8.3 `squeeze()`
 
`squeeze()` removes dimensions whose size is one.
 
```python
input_data = torch.tensor([[5.0, 80.0]])
 
print(input_data.shape)
 
input_data = input_data.squeeze()
 
print(input_data)
print(input_data.shape)
```
 
Output:
 
```text
torch.Size([1, 2])
 
tensor([ 5., 80.])
 
torch.Size([2])
```
 
We removed the dimension containing only one element.
 
**Remember:**
 
| Method | Purpose |
| --- | --- |
| `reshape()` | Changes tensor shape |
| `unsqueeze()` | Adds a dimension |
| `squeeze()` | Removes dimensions of size one |
 
## 9. Converting Between NumPy Arrays and PyTorch Tensors
 
Students have already worked with NumPy. Therefore, it is important to understand how NumPy and PyTorch work together.
 
### 9.1 NumPy Array to PyTorch Tensor
 
```python
import numpy as np
import torch
 
numpy_data = np.array([10, 20, 30])
 
torch_data = torch.from_numpy(numpy_data)
 
print(torch_data)
```
 
Output:
 
```text
tensor([10, 20, 30])
```
 
`torch.from_numpy()` converts a NumPy array into a PyTorch tensor.
 
**Important:** The resulting tensor and the original NumPy array share the same underlying memory. Changes to one can affect the other.
 
### 9.2 Using `torch.tensor()` with NumPy
 
```python
numpy_data = np.array([10, 20, 30])
 
torch_data = torch.tensor(numpy_data)
 
print(torch_data)
```
 
This also converts the NumPy array into a tensor.
 
However, `torch.tensor()` creates a copy of the data.
 
#### Difference between the two methods
 
| Method | Behaviour |
| --- | --- |
| `torch.from_numpy()` | Shares memory with the NumPy array |
| `torch.tensor()` | Creates a copy of the data |
 
### 9.3 PyTorch Tensor to NumPy Array
 
```python
torch_data = torch.tensor([10, 20, 30])
 
numpy_data = torch_data.numpy()
 
print(numpy_data)
```
 
Output:
 
```text
[10 20 30]
```
 
This works directly for a CPU tensor that does not require gradients.
 
For a tensor that requires gradients, use:
 
```python
numpy_data = torch_data.detach().cpu().numpy()
```
 
We will understand `detach()` and gradient tracking in the automatic differentiation section.
 
## 10. Understanding CPU and GPU in PyTorch
 
A computer can perform calculations using its CPU or GPU.
 
- **CPU:** General-purpose processor used for many computer operations.
- **GPU:** Processor designed to handle many calculations in parallel, which can be useful for deep learning.
- **CUDA → Compute Unified Device Architecture.**
 
PyTorch allows us to check GPU availability.
 
```python
import torch
 
print(torch.cuda.is_available())
```
 
If the output is:
 
```text
True
```
 
CUDA is available.
 
If the output is:
 
```text
False
```
 
CUDA is not available in the current environment.
 
We can select a device:
 
```python
device = torch.device(
    "cuda" if torch.cuda.is_available() else "cpu"
)
 
print(device)
```
 
We can move a tensor to that device:
 
```python
input_data = torch.tensor([5.0, 80.0])
 
input_data = input_data.to(device)
 
print(input_data.device)
```
 
**Important:** Operations involving multiple tensors generally require those tensors to be on the same device. We will use this when working with larger neural networks.
 
## 11. Implementing Activation Functions Using PyTorch
 
Now that we understand tensors and mathematical operations, we can implement activation functions using PyTorch.
 
Previously, we studied activation functions mathematically:
 
- Sigmoid
- ReLU
- Tanh
- Leaky ReLU
- Softmax
 
Now we will implement them in code.
 
### 11.1 Why Do We Need Activation Functions?
 
A neuron first calculates a weighted sum and adds a bias.
 
$$
Z = XW + b
$$
 
The activation function then transforms this result.
 
$$
A = f(Z)
$$
 
Where:
 
- $Z$ = Weighted sum plus bias.
- $f$ = Activation function.
- $A$ = Activated output.
 
Activation functions help neural networks learn nonlinear relationships.
 
Without nonlinear activation functions between layers, stacking multiple linear layers would still produce an overall linear transformation.
 
PyTorch provides activation functions through its `torch` and `torch.nn` modules.
 
We will first implement them using a manually connected neural network so that we can understand where each activation function is applied.
 
## 12. Implementing Sigmoid in a Neural Network
 
### 12.1 Sigmoid Formula
 
$$
\sigma(x) = \frac{1}{1+e^{-x}}
$$
 
Sigmoid converts numerical values into a range between 0 and 1.
 
It is commonly associated with the output layer of binary classification networks.
 
### 12.2 Complete Neural Network Using Sigmoid
 
Our neural network architecture:
 
```text
Input Layer
    2 Inputs
       |
       v
Hidden Layer
    3 Neurons
       |
       v
Sigmoid Activation
       |
       v
Output Layer
    1 Neuron
       |
       v
Sigmoid Activation
       |
       v
Final Output
```
 
#### Complete Code
 
```python
import torch
 
# Step 1: Input data
input_data = torch.tensor([5.0, 80.0])
 
# Step 2: Hidden layer weights
hidden_layer_weights = torch.tensor([
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
])
 
# Step 3: Hidden layer bias
hidden_layer_bias = torch.tensor([0.1, 0.2, 0.3])
 
# Step 4: Calculate hidden layer weighted sum
hidden_layer_weighted_sum = torch.matmul(
    input_data,
    hidden_layer_weights
) + hidden_layer_bias
 
# Step 5: Apply Sigmoid activation
hidden_layer_output = torch.sigmoid(
    hidden_layer_weighted_sum
)
 
# Step 6: Output layer weights
output_layer_weights = torch.tensor([0.2, 0.4, 0.5])
 
# Step 7: Output layer bias
output_layer_bias = torch.tensor(0.1)
 
# Step 8: Calculate output layer weighted sum
output_layer_weighted_sum = torch.matmul(
    hidden_layer_output,
    output_layer_weights
) + output_layer_bias
 
# Step 9: Apply Sigmoid to output layer
final_output = torch.sigmoid(output_layer_weighted_sum)
 
# Step 10: Classification
prediction = 1 if final_output.item() >= 0.5 else 0
 
print("Hidden Layer Weighted Sum:", hidden_layer_weighted_sum)
print("Hidden Layer Output:", hidden_layer_output)
print("Output Layer Weighted Sum:", output_layer_weighted_sum)
print("Final Output:", final_output)
print("Final Prediction:", prediction)
```
 
#### Understanding the Code Step by Step
 
**Step 1: Define Sigmoid**
 
```python
def sigmoid(values):
    result = 1 / (1 + torch.exp(-values))
    return result
```
 
- `values` represents the weighted sums received from neurons.
- `torch.exp(-values)` calculates the exponential term.
- The formula converts each input into a value between 0 and 1.
- `return result` gives the activated values back.
 
**Step 2: Define Input Data**
 
```python
input_data = torch.tensor([5.0, 80.0])
```
 
We have two input features.
 
**Steps 3 and 4: Define Weights and Biases**
 
```python
hidden_layer_weights = torch.tensor([
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
])
 
hidden_layer_bias = torch.tensor([0.1, 0.2, 0.3])
```
 
There are three neurons in the hidden layer.
 
Each neuron receives two inputs. Therefore, each neuron has two weights and one bias.
 
**Step 5: Calculate the Weighted Sum**
 
```python
hidden_layer_weighted_sum = torch.matmul(
    input_data,
    hidden_layer_weights
) + hidden_layer_bias
```
 
This calculates:
 
$$
Z = XW+b
$$
 
The output contains one weighted sum for each of the three hidden neurons.
 
**Step 6: Apply Sigmoid**
 
```python
hidden_layer_output = sigmoid(hidden_layer_weighted_sum)
```
 
Each hidden neuron passes its weighted sum through the Sigmoid activation function.
 
The three activated values become the input to the output layer.
 
**Steps 7 and 8: Define Output Layer Parameters**
 
```python
output_layer_weights = torch.tensor([0.2, 0.4, 0.5])
output_layer_bias = torch.tensor(0.1)
```
 
The output neuron receives three values from the hidden layer. Therefore, it needs three weights and one bias.
 
**Step 9: Calculate Output Layer Weighted Sum**
 
```python
output_layer_weighted_sum = torch.matmul(
    hidden_layer_output,
    output_layer_weights
) + output_layer_bias
```
 
This calculates the weighted sum of the three hidden-layer outputs.
 
**Step 10: Apply Sigmoid Again**
 
```python
final_output = sigmoid(output_layer_weighted_sum)
```
 
This produces the final output between 0 and 1.
 
**Step 11: Make a Classification**
 
```python
prediction = 1 if final_output.item() >= 0.5 else 0
```
 
We use 0.5 as the classification threshold.
 
- If the output is greater than or equal to 0.5, prediction is 1.
- If the output is less than 0.5, prediction is 0.
 
`.item()` extracts a standard Python number from a single-element tensor.
 
**Important:** This code performs a forward pass with manually specified weights. It does not train the neural network.
 
## 13. Implementing ReLU in a Neural Network
 
### 13.1 ReLU Formula
 
$$
ReLU(x)=\max(0,x)
$$
 
ReLU returns:
 
- The original value if it is positive.
- Zero if it is negative.
 
### 13.2 Complete Code
 
```python
import torch
 
# Step 1: Input data
input_data = torch.tensor([5.0, 80.0])
 
# Step 2: Hidden layer weights
hidden_layer_weights = torch.tensor([
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
])
 
# Step 3: Hidden layer bias
hidden_layer_bias = torch.tensor([0.1, 0.2, 0.3])
 
# Step 4: Calculate hidden layer weighted sum
hidden_layer_weighted_sum = torch.matmul(
    input_data,
    hidden_layer_weights
) + hidden_layer_bias
 
# Step 5: Apply ReLU activation
hidden_layer_output = torch.relu(hidden_layer_weighted_sum)
 
# Step 6: Output layer weights
output_layer_weights = torch.tensor([0.2, 0.4, 0.5])
 
# Step 7: Output layer bias
output_layer_bias = torch.tensor(0.1)
 
# Step 8: Calculate output layer weighted sum
output_layer_weighted_sum = torch.matmul(
    hidden_layer_output,
    output_layer_weights
) + output_layer_bias
 
# Step 9: Apply ReLU activation to output layer
final_output = torch.relu(output_layer_weighted_sum)
 
print("Hidden Layer Weighted Sum:", hidden_layer_weighted_sum)
print("Hidden Layer Output:", hidden_layer_output)
print("Output Layer Weighted Sum:", output_layer_weighted_sum)
print("Final Output:", final_output)
```
 
#### Understanding the ReLU Calculation
 
The hidden layer weighted sums are:
 
```text
tensor([25.1000, 50.2000, -1.5000])
```
 
ReLU applies:
 
$$
ReLU(25.1)=25.1
$$
 
$$
ReLU(50.2)=50.2
$$
 
$$
ReLU(-1.5)=0
$$
 
Therefore, the hidden layer output becomes:
 
```text
tensor([25.1000, 50.2000, 0.0000])
```
 
Notice that we used a different bias for the third neuron to demonstrate how ReLU handles a negative weighted sum.
 
**Why use ReLU in the hidden layer?**
 
ReLU is commonly used in hidden layers because it is computationally simple and helps neural networks learn nonlinear relationships.
 
The final output uses Sigmoid because this example represents binary classification.
 
## 14. Implementing Tanh in a Neural Network
 
### 14.1 Tanh Formula
 
$$
Tanh(x)=\frac{e^x-e^{-x}}{e^x+e^{-x}}
$$
 
Tanh converts values into a range between -1 and +1.
 
Unlike Sigmoid, Tanh is zero-centered.
 
### 14.2 Complete Code
 
```python
import torch
 
# Step 1: Input data
input_data = torch.tensor([5.0, 80.0])
 
# Step 2: Hidden layer weights
hidden_layer_weights = torch.tensor([
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
])
 
# Step 3: Hidden layer bias
hidden_layer_bias = torch.tensor([0.1, 0.2, 0.3])
 
# Step 4: Calculate hidden layer weighted sum
hidden_layer_weighted_sum = torch.matmul(
    input_data,
    hidden_layer_weights
) + hidden_layer_bias
 
# Step 5: Apply Tanh activation
hidden_layer_output = torch.tanh(
    hidden_layer_weighted_sum
)
 
# Step 6: Output layer weights
output_layer_weights = torch.tensor([0.2, 0.4, 0.5])
 
# Step 7: Output layer bias
output_layer_bias = torch.tensor(0.1)
 
# Step 8: Calculate output layer weighted sum
output_layer_weighted_sum = torch.matmul(
    hidden_layer_output,
    output_layer_weights
) + output_layer_bias
 
# Step 9: Apply Tanh to output layer
final_output = torch.tanh(output_layer_weighted_sum)
 
print("Hidden Layer Weighted Sum:", hidden_layer_weighted_sum)
print("Hidden Layer Output:", hidden_layer_output)
print("Output Layer Weighted Sum:", output_layer_weighted_sum)
print("Final Output:", final_output)
```
 
#### Understanding Tanh
 
Suppose the weighted sums are:
 
```text
tensor([25.1000, 50.2000, -1.5000])
```
 
Tanh transforms them approximately into:
 
```text
tensor([1.0000, 1.0000, -0.9051])
```
 
The first two values are close to 1 because Tanh approaches 1 for large positive inputs.
 
The third value is negative, so its Tanh output is also negative.
 
**Why use Tanh?**
 
Tanh is useful when a zero-centered activation is desired. However, it can suffer from vanishing gradients for very large positive or negative inputs.
 
## 15. Implementing Leaky ReLU in a Neural Network
 
### 15.1 Leaky ReLU Formula
 
$$
LeakyReLU(x)=
\begin{cases}
x & \text{if }x>0\\
\alpha x & \text{if }x\leq0
\end{cases}
$$
 
Here, $\alpha$ is a small positive number, commonly 0.01.
 
Unlike ReLU, Leaky ReLU does not convert every negative input to zero. It allows a small negative output.
 
### 15.2 Complete Code
 
```python
import torch
 
# Step 1: Input data
input_data = torch.tensor([5.0, 80.0])
 
# Step 2: Hidden layer weights
hidden_layer_weights = torch.tensor([
    [0.2, 0.4, 0.5],
    [0.3, 0.6, 0.7]
])
 
# Step 3: Hidden layer bias
hidden_layer_bias = torch.tensor([0.1, 0.2, 0.3])
 
# Step 4: Calculate hidden layer weighted sum
hidden_layer_weighted_sum = torch.matmul(
    input_data,
    hidden_layer_weights
) + hidden_layer_bias
 
# Step 5: Apply Leaky ReLU activation
hidden_layer_output = torch.nn.functional.leaky_relu(
    hidden_layer_weighted_sum,
    negative_slope=0.01
)
 
# Step 6: Output layer weights
output_layer_weights = torch.tensor([0.2, 0.4, 0.5])
 
# Step 7: Output layer bias
output_layer_bias = torch.tensor(0.1)
 
# Step 8: Calculate output layer weighted sum
output_layer_weighted_sum = torch.matmul(
    hidden_layer_output,
    output_layer_weights
) + output_layer_bias
 
# Step 9: Apply Leaky ReLU to output layer
final_output = torch.nn.functional.leaky_relu(
    output_layer_weighted_sum,
    negative_slope=0.01
)
 
print("Hidden Layer Weighted Sum:", hidden_layer_weighted_sum)
print("Hidden Layer Output:", hidden_layer_output)
print("Output Layer Weighted Sum:", output_layer_weighted_sum)
print("Final Output:", final_output)
```
 
#### Understanding Leaky ReLU
 
Suppose a neuron receives:
 
```text
-1.5
```
 
With standard ReLU:
 
$$
ReLU(-1.5)=0
$$
 
With Leaky ReLU:
 
$$
LeakyReLU(-1.5)=0.01\times(-1.5)
$$
 
$$
=-0.015
$$
 
The negative value is not completely removed.
 
**Why use Leaky ReLU?**
 
It helps address the dying ReLU problem, where a ReLU neuron can remain inactive when it repeatedly receives negative inputs.
 
## 16. Implementing Softmax
 
### 16.1 What is Softmax?
 
**Softmax is an activation function that converts a collection of numerical values into probabilities whose sum is 1.**
 
It is commonly used in the output layer of multiclass classification networks.
 
#### Formula
 
$$
Softmax(x_i)=\frac{e^{x_i}}{\sum_j e^{x_j}}
$$
 
Each output represents the relative probability assigned to one class.
 
### 16.2 Example: Medicine Classification
 
Suppose a neural network predicts one of three medicine categories:
 
1. Antibiotic
2. Painkiller
3. Antacid
 
The output layer produces three numerical values:
 
```text
[2.0, 1.0, 0.5]
```
 
These are called logits. They are not probabilities yet.
 
## 17. Comparing Activation Functions in PyTorch
 
| Activation | Output Range | Common Usage |
| --- | --- | --- |
| Sigmoid | 0 to 1 | Binary classification output |
| ReLU | 0 to infinity | Hidden layers |
| Tanh | -1 to 1 | Hidden layers |
| Leaky ReLU | Negative and positive values | Hidden layers |
 
### 17.1 Using PyTorch's Built-in Activation Functions
 
Instead of writing every activation function manually, PyTorch also provides built-in functions.
 
```python
import torch
 
values = torch.tensor([-2.0, -1.0, 0.0, 1.0, 2.0])
 
print("Sigmoid:", torch.sigmoid(values))
 
print("ReLU:", torch.relu(values))
 
print("Tanh:", torch.tanh(values))
 
print("Leaky ReLU:", torch.nn.functional.leaky_relu(values))
 
```
 
These functions perform the same activation operations we implemented manually.
 
**Why learn both approaches?**
 
- Manual implementation helps us understand the mathematical operation.
- Built-in functions make neural network code easier to write and maintain.
 
 