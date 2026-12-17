# Student Pass/Fail Prediction (PyTorch Neural Network)

A small neural network that uses a student's **study hours** and **attendance** to predict **Pass** or **Fail**.

## 1. How to run

```bash
pip install torch
```

## 2. Dataset

| Student | Study hours | Attendance (%) | Result |
|---|---|---|---|
| 1 | 2 | 40 | Fail (0) |
| 2 | 3 | 45 | Fail (0) |
| 3 | 4 | 60 | Fail (0) |
| 4 | 5 | 65 | Pass (1) |
| 5 | 6 | 75 | Pass (1) |
| 6 | 7 | 85 | Pass (1) |
| 7 | 8 | 90 | Pass (1) |

Inputs have shape `(7, 2)` and labels have shape `(7, 1)`.

## 3. Network structure

![Network structure](https://www.image2url.com/r2/default/images/1797491107583-b836463b-6adb-4c61-8cfd-ae66cb33e949.png)

## 4. Normalization

"Normalization converts input values into a common scale, usually between 0 and 1. It helps prevent features with larger numerical ranges from dominating the learning process simply because their numbers are bigger."

One important point: Normalization does not change the original meaning of the data. It only changes its numerical scale.

### **1. Original Input Data**

Your dataset contains two input features:

- `study_hours`
- `attendance`

| Student   | Study Hours | Attendance |
| --------- | ----------- | ---------- |
| Student 1 | 2           | 40         |
| Student 2 | 3           | 45         |
| Student 3 | 4           | 60         |
| Student 4 | 5           | 65         |
| Student 5 | 6           | 75         |
| Student 6 | 7           | 85         |
| Student 7 | 8           | 90         |

### **2. Find Minimum and Maximum Values**

Your code:

```
minimum_values = input_data.min(dim=0).values
maximum_values = input_data.max(dim=0).values
```

Here, `dim=0` means we calculate minimum and maximum values column-wise.

**Minimum values:**

- Minimum study hours = 2
- Minimum attendance = 40

Output:

```
tensor([ 2., 40.])
```

**Maximum values:**

- Maximum study hours = 8
- Maximum attendance = 90

Output:

```
tensor([ 8., 90.])
```

So:

```
minimum_values = [2, 40]
maximum_values = [8, 90]
```

### **3. Apply the Normalization Formula**

We are using Min-Max Normalization.

$$ X_{normalized} = \frac{X-X_{min}}{X_{max}-X_{min}} $$

Let's calculate each student.

**Student 1**

Original input:

```
[2, 40]
```

Study hours:

$$ \frac{2-2}{8-2}=\frac{0}{6}=0 $$

Attendance:

$$ \frac{40-40}{90-40}=\frac{0}{50}=0 $$

Normalized output:

```
[0.0, 0.0]
```

**Student 2**

Original input:

```
[3, 45]
```

Study hours:

$$ \frac{3-2}{8-2}=\frac{1}{6}=0.1667 $$

Attendance:

$$ \frac{45-40}{90-40}=\frac{5}{50}=0.1 $$

Normalized output:

```
[0.1667, 0.1]
```

**Student 3**

Original input:

```
[4, 60]
```

Study hours:

$$ \frac{4-2}{8-2}=\frac{2}{6}=0.3333 $$

Attendance:

$$ \frac{60-40}{90-40}=\frac{20}{50}=0.4 $$

Normalized output:

```
[0.3333, 0.4]
```

**Student 4**

Original input:

```
[5, 65]
```

Study hours:

$$ \frac{5-2}{8-2}=\frac{3}{6}=0.5 $$

Attendance:

$$ \frac{65-40}{90-40}=\frac{25}{50}=0.5 $$

Normalized output:

```
[0.5, 0.5]
```

**Student 5**

Original input:

```
[6, 75]
```

Study hours:

$$ \frac{6-2}{8-2}=\frac{4}{6}=0.6667 $$

Attendance:

$$ \frac{75-40}{90-40}=\frac{35}{50}=0.7 $$

Normalized output:

```
[0.6667, 0.7]
```

**Student 6**

Original input:

```
[7, 85]
```

Study hours:

$$ \frac{7-2}{8-2}=\frac{5}{6}=0.8333 $$

Attendance:

$$ \frac{85-40}{90-40}=\frac{45}{50}=0.9 $$

Normalized output:

```
[0.8333, 0.9]
```

**Student 7**

Original input:

```
[8, 90]
```

Study hours:

$$ \frac{8-2}{8-2}=\frac{6}{6}=1 $$

Attendance:

$$ \frac{90-40}{90-40}=\frac{50}{50}=1 $$

Normalized output:

```
[1.0, 1.0]
```

### **4. Final Normalized Dataset**

Final output

| Student | Original Input | Normalized Input |
| ------- | -------------- | ---------------- |
| 1       | [2, 40]        | [0.0000, 0.0000] |
| 2       | [3, 45]        | [0.1667, 0.1000] |
| 3       | [4, 60]        | [0.3333, 0.4000] |
| 4       | [5, 65]        | [0.5000, 0.5000] |
| 5       | [6, 75]        | [0.6667, 0.7000] |
| 6       | [7, 85]        | [0.8333, 0.9000] |
| 7       | [8, 90]        | [1.0000, 1.0000] |

### **5. What happens in PyTorch?**

Your code:

```
normalized_data = (
    (input_data - minimum_values) /
    (maximum_values - minimum_values)
)
```

PyTorch automatically performs these operations:

**First:**

```
input_data - minimum_values
```

It subtracts `[2, 40]` from every row.

For example:

```
[3, 45] - [2, 40] = [1, 5]
```

**Second:**

```
maximum_values - minimum_values
```

```
[8, 90] - [2, 40] = [6, 50]
```

**Third:**

It divides each row by `[6, 50]`.

```
[1, 5] / [6, 50]
= [0.1667, 0.1]
```

This happens for all seven students because of broadcasting.

### **6. Why do we normalize?**

Before normalization:

- Study hours range from 2 to 8.
- Attendance ranges from 40 to 90.

After normalization:

- Study hours range from 0 to 1.
- Attendance ranges from 0 to 1.

Both features now have the same scale.

## 5. Training: forward and backward pass

```
FORWARD PASS (make a prediction)  ------------------------>

 Inputs --> Hidden layer --> Output layer --> Prediction --> LOSS
            (ReLU)           (Sigmoid)                       |
                                                             |
 <------------------------  BACKWARD PASS (backpropagation) -+
            find the gradient of every weight and bias

                              |
                              v
               OPTIMIZER (Adam) updates weights and biases
                              |
                              v
                 Repeat for 1000 epochs
```

| Part | Code | What it does |
|---|---|---|
| Forward pass | `torch.matmul`, `relu`, `sigmoid` | Turns inputs into a probability |
| Loss | `loss_function(final_output, actual_results)` | Measures the error |
| Clear gradients | `optimizer.zero_grad()` | Removes the previous gradients |
| Backward pass | `loss.backward()` | Calculates how each weight and bias affects the loss |
| Optimizer | `optimizer.step()` | Changes weights and biases to reduce the loss |

`loss.backward()` only calculates the gradients. `optimizer.step()` is what changes the values.

## 6. Prediction

A probability of **0.5 or higher** means **Pass**. Anything lower means **Fail**.

## 7. Limitations

- Only 7 students, which is very little data.
- The model is tested on the same data it learned from, so accuracy on new students is unknown.
- This is for learning only, not for deciding real results.

## 8. Complete code

```python
import torch  # PyTorch: tensors, automatic gradients, optimizers

# ---------------- Step 1: Create dataset ----------------
# Each student has 2 inputs (study_hours, attendance) and 1 answer (result)
# result: 0 = Fail, 1 = Pass
student_data = [
    {"study_hours": 2, "attendance": 40, "result": 0},
    {"study_hours": 3, "attendance": 45, "result": 0},
    {"study_hours": 4, "attendance": 60, "result": 0},
    {"study_hours": 5, "attendance": 65, "result": 1},
    {"study_hours": 6, "attendance": 75, "result": 1},
    {"study_hours": 7, "attendance": 85, "result": 1},
    {"study_hours": 8, "attendance": 90, "result": 1}
]

# ---------------- Step 2: Extract input features ----------------
# Build a table of 7 rows x 2 columns, e.g. first row is [2, 40]
input_data = torch.tensor([
    [student["study_hours"], student["attendance"]]  # one row per student
    for student in student_data                      # loop over all students
], dtype=torch.float32)                              # decimals are needed for training

# ---------------- Step 3: Extract actual labels ----------------
# Table of 7 rows x 1 column, same shape as the network output
actual_results = torch.tensor([
    [student["result"]] for student in student_data
], dtype=torch.float32)                              # BCELoss needs float labels

# print(actual_results)

# ---------------- Step 4: Normalize inputs ----------------
# Put both features on the same 0 to 1 scale
minimum_values = input_data.min(dim=0).values  # smallest of each column: [2, 40]
maximum_values = input_data.max(dim=0).values  # largest of each column:  [8, 90]

# Formula: (x - minimum) / (maximum - minimum)
normalized_data = (
    (input_data - minimum_values) /
    (maximum_values - minimum_values)
)

# Example for student [3, 45]:
# [3, 45] - [2, 40] = [1, 5]
# [8, 90] - [2, 40] = [6, 50]
# [1, 5] / [6, 50]  = [0.167, 0.100]

# ---------------- Step 5: Weights and biases ----------------
torch.manual_seed(42)  # same random numbers on every run

# Hidden layer: 2 inputs -> 3 neurons
# requires_grad=True tells PyTorch to calculate gradients for these
hidden_layer_weights = torch.rand(2, 3, requires_grad=True)  # 6 weights
hidden_layer_bias = torch.rand(3, requires_grad=True)        # 1 bias per neuron

# Output layer: 3 inputs -> 1 output
output_layer_weights = torch.rand(3, 1, requires_grad=True)  # 3 weights
output_layer_bias = torch.rand(1, requires_grad=True)        # 1 bias
# Total learnable numbers: 6 + 3 + 3 + 1 = 13

# ---------------- Step 6: Loss function ----------------
# Binary Cross Entropy: small when the probability is close to the true answer
loss_function = torch.nn.BCELoss()

# ---------------- Step 7: Optimizer ----------------
# Adam changes the weights and biases to reduce the loss
optimizer = torch.optim.Adam(
    [
        hidden_layer_weights,
        hidden_layer_bias,
        output_layer_weights,
        output_layer_bias
    ],
    lr=0.01  # learning rate: controls the size of each update
)

# ---------------- Step 8: Training loop ----------------
epochs = 1000  # one epoch = one pass over all 7 students

for epoch in range(epochs):  # epoch goes from 0 to 999

    # Hidden layer: (inputs x weights) + bias, shape (7, 3)
    hidden_layer_weighted_sum = torch.matmul(
        normalized_data,
        hidden_layer_weights
    ) + hidden_layer_bias

    # ReLU: negative values become 0, positive values stay the same
    hidden_layer_output = torch.relu(
        hidden_layer_weighted_sum
    )

    # Output layer: (hidden x weights) + bias, shape (7, 1)
    output_layer_weighted_sum = torch.matmul(
        hidden_layer_output,
        output_layer_weights
    ) + output_layer_bias

    # Sigmoid: turns any number into a probability between 0 and 1
    final_output = torch.sigmoid(
        output_layer_weighted_sum
    )

    # Compare predictions with the real answers
    loss = loss_function(final_output, actual_results)

    # Clear old gradients, otherwise PyTorch adds them together
    optimizer.zero_grad()

    # Backpropagation: find how each weight and bias affects the loss
    loss.backward()

    # Update weights and biases
    optimizer.step()

    # Print the loss every 100 epochs
    if (epoch + 1) % 100 == 0:
        print(
            f"Epoch [{epoch + 1}/{epochs}], "
            f"Loss: {loss.item():.4f}"  # .item() gives a plain Python number
        )

# ---------------- Step 9: Final predictions ----------------
with torch.no_grad():  # no training now, so gradients are not needed

    # Same forward pass again, using the trained weights
    hidden_layer_output = torch.relu(
        torch.matmul(normalized_data, hidden_layer_weights)
        + hidden_layer_bias
    )

    output_layer_weighted_sum = torch.matmul(
        hidden_layer_output,
        output_layer_weights
    ) + output_layer_bias

    final_output = torch.sigmoid(output_layer_weighted_sum)  # probabilities
    print(final_output, "final_output")

    # 0.5 or more -> True -> 1 (Pass), otherwise 0 (Fail)
    predictions = (final_output >= 0.5).int()

# ---------------- Step 10: Display results ----------------
print("\nFinal Predictions:")

for i in range(len(student_data)):  # i goes from 0 to 6

    print(f"\nStudent {i + 1}")                        # show numbering from 1
    print("Study Hours:", input_data[i][0].item())     # original value
    print("Attendance:", input_data[i][1].item())      # original value

    print("Actual Result:",
          "Pass" if actual_results[i].item() == 1 else "Fail")

    print("Predicted Probability:",
          round(final_output[i].item(), 4))            # 4 decimal places

    print("Predicted Result:",
          "Pass" if predictions[i].item() == 1 else "Fail")

    print("--------------------------")
```