# Backpropagation and Gradient Descent
 
## Part 1: Understanding Derivatives
 
### 1. Introduction to Backpropagation
 
In a neural network, input data enters the network. Neurons do calculations using weights and biases, and then the network gives a prediction.
 
If the prediction is wrong:
 
- How will the model know how wrong the prediction is?
- How will the model know how much to change each weight?
- How will the biases be updated?
 
First, we calculate the **Loss**. After that, **Backpropagation** starts. In Backpropagation, we go backward from the output and calculate how much each weight and bias affects the Loss. To calculate this effect, we use Derivatives, Partial Derivatives and the Chain Rule.
 
```
             FORWARD PASS
 
Input → Hidden Layer → Output → Prediction
                                      |
                                      v
                                 Loss Calculation
 
             BACKWARD PASS
 
Input ← Hidden Layer ← Output ← Loss
          |
          v
    Calculate Gradients
```
 
In the Forward Pass, information moves from input to output. In the Backward Pass, gradients are calculated backward from the Loss.
 
![Forward and Backward Pass](https://www.image2url.com/r2/default/images/1797911127922-8d8bd632-64b5-4337-853a-2d87d0e47be7.png)
 
### 2. What is a Derivative?
 
A derivative tells us the rate at which one variable changes when another variable changes.
 
**Example:** y = 2x
 
| x | y |
| --- | --- |
| 1 | 2 |
| 2 | 4 |
| 3 | 6 |
| 4 | 8 |
 
When x increases by 1, y increases by 2. So y changes at 2 times the rate of x.
 
```
dy/dx = 2
```
 
- dy = a small change in y.
- dx = a small change in x.
- dy/dx = the rate of change of y compared with the change in x.
 
We can also understand a derivative as the **slope** of a graph.
 
#### Three Types of Slope
 
1. **Positive Slope:** The graph goes up. When x increases, y increases.
2. **Negative Slope:** The graph goes down. When x increases, y decreases.
3. **Zero Slope:** The graph is flat at that point. The slope is zero.
 
![Three Types of Slope](https://www.image2url.com/r2/default/images/1797911790108-1d168f77-2d55-4cb5-958c-f42a749710a4.png)
 
**Connection with Deep Learning:** Suppose the X-axis is Weight and the Y-axis is Loss. The derivative tells us the rate at which Loss changes at the current weight.
 
- Positive gradient: Loss tends to increase when the weight increases.
- Negative gradient: Loss tends to decrease when the weight increases.
- Zero gradient: The slope of the Loss is zero at that point.
 
We use this information to update the weights.
 
## Part 2: Partial Derivatives and Gradient
 
### 3. What is a Partial Derivative?
 
A neural network has many weights and biases. Suppose the Loss depends on two parameters: weight (w) and bias (b). We need to calculate separately:
 
1. How much does the Loss change when the weight changes?
2. How much does the Loss change when the bias changes?
 
When a function has many variables and we find the derivative with respect to one of them, it is called a **Partial Derivative**. During this calculation, we keep the other variables constant.
 
**Example:** L = w² + b²
 
Here, the Loss depends on both weight and bias.
 
```
With respect to weight (bias is constant):   ∂L/∂w = 2w
With respect to bias (weight is constant):   ∂L/∂b = 2b
```
 
Keeping a variable constant does not mean it is fixed forever. It only means we do not change it while calculating that derivative.
 
| Derivative | Partial Derivative |
| --- | --- |
| Derivative of a single-variable function | Derivative of a multiple-variable function with respect to one variable |
| dy/dx | ∂L/∂w |
| Simple functions | Multiple parameters of a neural network |
 
### 4. Neural Network Example: Weight and Bias Gradients
 
Suppose a neural network is predicting a student's result. The formula of the neuron is:
 
```
Prediction = (Input × Weight) + Bias
```
 
Given values:
 
- Input x = 2
- Weight w = 3
- Bias b = 1
- Actual Output y = 5
 
**Step 1: Calculate the Prediction**
 
```
ŷ = (x × w) + b
ŷ = (2 × 3) + 1
ŷ = 7
```
 
The network predicted 7, but the actual answer is 5.
 
**Step 2: Calculate the Loss** (MSE for this single example)
 
```
L = (ŷ − y)²
L = (7 − 5)²
L = 4
```
 
Now we need to find how much the Loss changes when the weight and bias change.
 
**Step 3: Calculate the Weight Gradient**
 
```
L = (xw + b − y)²
∂L/∂w = 2(xw + b − y) × x
      = 2((2 × 3) + 1 − 5) × 2
      = 2(7 − 5) × 2
      = 2 × 2 × 2
      = 8
```
 
We multiply by x because the weight is multiplied by the input in the prediction. The weight gradient is **+8**.
 
**Step 4: Calculate the Bias Gradient**
 
```
∂L/∂b = 2(xw + b − y) × 1
      = 2((2 × 3) + 1 − 5) × 1
      = 2(7 − 5) × 1
      = 2 × 2 × 1
      = 4
```
 
We multiply by 1 because the bias is added directly to the prediction. The bias gradient is **+4**.
 
### 5. What is a Gradient?
 
We calculated:
 
- Weight gradient = 8
- Bias gradient = 4
 
When we collect the partial derivatives of all trainable parameters of a model, the collection is called the **Gradient**. It tells us the rate and direction in which the Loss changes when each parameter changes.
 
```
Gradient = [∂L/∂w, ∂L/∂b]
Gradient = [8, 4]
```
 
Here, 8 is the weight gradient and 4 is the bias gradient. If a network has 100 weights and 50 biases, we calculate the gradients of all these parameters.
 
- **Partial Derivative:** The gradient of one particular parameter.
- **Gradient:** The collection of partial derivatives of all parameters.
 
## Part 3: Chain Rule
 
![Chain Rule](https://www.image2url.com/r2/default/images/1797911871362-c0a24775-743b-44b4-a23f-7158bef01dbe.png)
 
### 6. Why Do We Need the Chain Rule?
 
In the simple neuron example, the prediction was calculated directly from the weight and bias, and then the Loss was calculated. Real neural networks have many layers. The output of one layer becomes the input of the next layer.
 
- The weight of the first layer changes.
- This changes the output of the first layer.
- The output of the first layer affects the second layer.
- The output of the second layer affects the final prediction.
- The final prediction affects the Loss.
 
So, how much does the final Loss change when a first-layer weight changes? To answer this, we must calculate the effect of all the connections in between. We use the **Chain Rule** for this.
 
```
       x                 y                 L
       |                 |                 |
       └──── affects ────┘                 |
                         └── affects ──────┘
 
       x → y → L
```
 
x does not affect the Loss directly. First x affects y, and then y affects L.
 
### 7. What is the Chain Rule?
 
The Chain Rule is a mathematical rule used when one variable affects the final output through another variable.
 
If x affects y, and y affects L, then x also affects L indirectly. We calculate the derivatives of the connected operations and multiply them.
 
```
dL/dx = (dL/dy) × (dy/dx)
```
 
- dL/dy: how much the Loss changes when y changes.
- dy/dx: how much y changes when x changes.
- dL/dx: how much the final Loss changes when x changes.
 
**Numerical Example:** y = 2x, L = y², and x = 3
 
```
Step 1: Forward calculation
        y = 2 × 3 = 6
        L = 6² = 36
 
Step 2: Loss derivative
        dL/dy = 2y = 2 × 6 = 12
 
Step 3: y derivative
        dy/dx = 2
 
Step 4: Chain Rule
        dL/dx = (dL/dy) × (dy/dx) = 12 × 2 = 24
```
 
The derivative of Loss with respect to x is **24**. This means that near the current point, a small change in x changes the Loss by about 24 times that change.
 
### 8. Chain Rule in a Neural Network
 
Suppose we have one input, one hidden neuron and one output neuron.
 
**Forward Pass**
 
```
z1 = w1·x + b1
a1 = f(z1)
z2 = w2·a1 + b2
L  = (z2 − y)²
```
 
- x = Input
- w1 = Hidden layer weight
- b1 = Hidden layer bias
- z1 = Hidden layer weighted sum
- a1 = Hidden layer activation output
- w2 = Output layer weight
- b2 = Output layer bias
- z2 = Prediction
- y = Actual output
- L = Loss
 
```
   FORWARD PASS              BACKWARD PASS
 
   Input                     Loss
     |                         |
     v                         v
   z1 = w1x + b1              z2
     |                         |
     v                         v
   a1 = f(z1)                 a1
     |                         |
     v                         v
   z2 = w2a1 + b2             z1
     |                         |
     v                         v
   Loss                       w1
```
 
To find the gradient of w1, follow the effect: w1 changes z1, z1 changes a1, a1 changes z2, and z2 changes the Loss. By the Chain Rule, we multiply the derivatives of all these connections.
 
**Weight Gradient Formula**
 
```
∂L/∂w1 = (∂L/∂z2) × (∂z2/∂a1) × (∂a1/∂z1) × (∂z1/∂w1)
```
 
We calculate backward from the Loss until we reach w1. In the same way, we can calculate the gradients of b1, w2 and b2. If there are multiple paths from a weight to the Loss, we calculate the derivative product of each path and add them.
 
**Bias Gradient Formula**
 
```
∂L/∂b1 = (∂L/∂z2) × (∂z2/∂a1) × (∂a1/∂z1) × (∂z1/∂b1)
```
 
Both weight and bias gradients are calculated with the same Chain Rule. Only the last derivative changes, based on the parameter you want.
 
## Part 4: Backpropagation Algorithm
 
### 9. What is Backpropagation?
 
Backpropagation is the process of calculating gradients in a neural network. Derivatives are calculated backward, starting from the Loss.
 
1. **Derivatives** are used to calculate the rate of change.
2. **Partial Derivatives** are used to calculate the gradient of each weight and bias.
3. **Chain Rule** is used when a parameter affects the Loss through many connected operations.
4. Collecting all partial derivatives gives the **Gradient**.
 
Backpropagation calculates the gradients of all trainable weights and biases in the network.
 
**Important:** Backpropagation does not update weights and biases by itself. It only calculates gradients. An **Optimizer** updates the parameters.
 
```
Loss Calculation
       |
       v
Backpropagation
       |
       v
Derivative + Partial Derivative
       |
       v
Chain Rule
       |
       v
Calculate All Gradients
       |
       v
Optimizer
       |
       v
Update Weights and Biases
```
 
## Part 5: Gradient Descent and Mathematical Foundations
 
### 10. What is Gradient Descent?
 
Calculating gradients alone does not improve the prediction. We must update the weights and biases. So we need to know in which direction to change a weight, and by how much.
 
The gradient gives us information about the direction. **Gradient Descent** is an optimization algorithm that uses gradients to update parameters and reduce the Loss. Its goal is to reach the minimum value of the Loss Function.
 
```
Loss
 ^
 |  \                       /
 |   \                     /
 |    \                   /
 |     \                 /
 |      \_______________/
 |             *
 |          Minimum
 +--------------------------------> Weight
```
 
Imagine you are standing on a hill and want to reach the lowest point. The gradient tells you the direction of the slope. Gradient Descent helps you step in the opposite direction of the slope, so that the Loss becomes smaller.
 
### 11. Mathematical Foundation of Gradient Descent
 
```
w_new = w_old − Learning Rate × ∂L/∂w
b_new = b_old − Learning Rate × ∂L/∂b
```
 
- w_old = Current weight
- w_new = Updated weight
- b_old = Current bias
- b_new = Updated bias
- Learning Rate = Size of the update step
- ∂L/∂w = Weight gradient
- ∂L/∂b = Bias gradient
 
The weight and bias update formulas are the same. Only their gradients are different.
 
**Example: Weight Update** (Old Weight = 3, Weight Gradient = 8, Learning Rate = 0.1)
 
```
w_new = 3 − (0.1 × 8)
w_new = 2.2
```
 
The weight changed from 3 to 2.2.
 
**Example: Bias Update** (Old Bias = 1, Bias Gradient = 4, Learning Rate = 0.1)
 
```
b_new = 1 − (0.1 × 4)
b_new = 0.6
```
 
The bias changed from 1 to 0.6. All weights and biases in the network are updated in the same way.
 
### 12. What is the Learning Rate?
 
The Learning Rate decides how big a step the weights and biases take in each update.
 
Suppose Old Weight = 2 and Gradient = 4.
 
```
Learning Rate = 0.1:    w_new = 2 − (0.1 × 4)  = 1.6
Learning Rate = 0.01:   w_new = 2 − (0.01 × 4) = 1.96
```
 
With 0.1, the weight changed by 0.4. With 0.01, it changed by 0.04. A bigger Learning Rate gives a bigger update step, and a smaller Learning Rate gives a smaller step.
 
| Learning Rate | Effect |
| --- | --- |
| Too High | Loss may cross the minimum, or training may become unstable. |
| Too Low | Training may become very slow. |
| Suitable | The model can reduce the Loss gradually. |
 
After each update, the model predicts again with the updated weights and biases. Then the Loss and gradients are calculated, and the parameters are updated again. This repeats for many iterations and epochs.
 
## Part 6: Optimizer and Gradient Descent
 
### 13. What is an Optimizer?
 
Gradient Descent is an optimization algorithm. An Optimizer applies the selected update algorithm during training. Simple Gradient Descent uses the gradient and the Learning Rate in its update rule.
 
In Deep Learning, we can use different optimizers, such as:
 
- SGD
- Momentum
- RMSprop
- Adam
 
They provide different methods to update parameters. For example, SGD uses a basic gradient-based update, while Adam also uses moving averages of the gradients.
 
**Remember:**
 
- **Gradient:** Information about the effect of a parameter on the Loss.
- **Gradient Descent:** An algorithm that updates parameters to reduce the Loss.
- **Optimizer:** The component that applies the selected update algorithm.
 
## Part 7: Types of Gradient Descent
 
### 14. Why Do We Need Different Types?
 
If we have 10,000 training examples, how many should we use for each update: all of them, only one, or a few? Based on this, there are three types of Gradient Descent:
 
1. Batch Gradient Descent
2. Stochastic Gradient Descent
3. Mini-Batch Gradient Descent
 
### 15. Batch Gradient Descent
 
Suppose we have 1,000 training examples. Batch Gradient Descent uses all 1,000 examples to calculate the Loss and gradients, and then updates the weights and biases. So the model processes the whole training dataset before one update.
 
```
Dataset: 1000 Examples
 
[1, 2, 3, 4, 5, ... 1000]
              |
              v
      Calculate Total Loss
              |
              v
      Calculate Gradients
              |
              v
       Update Parameters
```
 
**Advantages:**
 
- The gradient is based on the whole dataset.
- Updates can be comparatively stable.
 
**Disadvantages:**
 
- Large datasets may need more memory and computation.
- The whole dataset must be processed for one update.
 
### 16. Stochastic Gradient Descent (SGD)
 
SGD uses only one training example at a time to calculate the Loss and gradient, and then updates the parameters. Then it takes the next example and updates again. So there is an update after every training example.
 
```
Example 1 → Gradient → Update
Example 2 → Gradient → Update
Example 3 → Gradient → Update
Example 4 → Gradient → Update
          ...
Example 1000 → Gradient → Update
```
 
**Advantages:**
 
- Updates happen frequently.
- Processing one example needs less memory, even with large datasets.
 
**Disadvantages:**
 
- Updates can be noisy.
- The Loss can fluctuate.
 
### 17. Mini-Batch Gradient Descent
 
Mini-Batch Gradient Descent divides the dataset into small groups. With 1,000 examples and a batch size of 100, we get 10 mini-batches. The Loss and gradients are calculated from the 100 examples in a mini-batch, the parameters are updated, and then the next mini-batch is processed.
 
```
Total Dataset = 1000 Examples
 
Batch 1  [1 - 100]       → Gradient → Update
Batch 2  [101 - 200]     → Gradient → Update
Batch 3  [201 - 300]     → Gradient → Update
Batch 4  [301 - 400]     → Gradient → Update
...
Batch 10 [901 - 1000]    → Gradient → Update
```
 
**Advantages:**
 
- Each update processes less data than Batch Gradient Descent.
- Gradients are generally less noisy than in SGD.
- It is commonly used in practical Deep Learning.
 
**Disadvantages:**
 
- You have to select a batch size.
- Performance depends on the batch size and hardware.
 
### 18. Comparison of All Three Types
 
| Feature | Batch GD | Stochastic GD | Mini-Batch GD |
| --- | --- | --- | --- |
| Examples per update | All examples | 1 example | Small group |
| Updates per epoch | 1 | N | N / Batch Size |
| Gradient | Full dataset | Single example | Mini-batch |
| Update behaviour | Stable | Noisy | Balanced |
| Memory requirement | Higher | Low | Moderate |
 
**Epoch:** When the model has processed the whole training dataset once, it is called one epoch. With 1,000 examples:
 
- Batch GD: 1 update per epoch.
- SGD: 1,000 updates per epoch.
- Mini-Batch GD with batch size 100: 10 updates per epoch.
 
This is true when the whole dataset is processed once, including any incomplete last batch.
 
## Part 8: Complete Training Flow
 
### 19. How Everything Works Together
 
1. The model takes input and makes a prediction through Forward Propagation.
2. The Loss Function compares the prediction with the actual output and calculates the Loss.
3. Backpropagation calculates the gradient of every weight and bias using Derivatives, Partial Derivatives and the Chain Rule.
4. The Optimizer uses the gradients to update the weights and biases.
5. The model predicts again with the updated parameters.
 
This repeats for many iterations and epochs, so the model gradually learns to make better predictions.
 
```
                 TRAINING START
                       |
                       v
                   Input Data
                       |
                       v
                Forward Propagation
                       |
                       v
                   Prediction
                       |
                       v
                 Loss Calculation
                       |
                       v
                Backpropagation
                       |
                       v
                   Derivatives
                       |
                       v
                Partial Derivatives
                       |
                       v
                   Chain Rule
                       |
                       v
                Calculate Gradients
                       |
                       v
                    Optimizer
                       |
                       v
              Update Weights and Biases
                       |
                       v
               Next Forward Pass
                       |
                       v
              Repeat for More Epochs
```
 