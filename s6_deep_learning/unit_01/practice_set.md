# Practice Tasks: Implement Neural Networks Using PyTorch

## Task 1: Predict Whether a Customer Will Purchase a Product

Create your own dataset containing at least 20 customer records.

### Input Features

1. Time spent on the website (in minutes).
2. Number of products viewed by the customer.
3. Number of times the customer visited the website.

### Target (Actual Result)

- 0 = Not Purchased
- 1 = Purchased

### Example Dataset

| Customer | Time Spent (Minutes) | Products Viewed | Website Visits | Actual Result |
|---|---:|---:|---:|---:|
| 1 | 5 | 1 | 1 | 0 |
| 2 | 10 | 2 | 2 | 0 |
| 3 | 15 | 3 | 2 | 0 |
| 4 | 20 | 5 | 3 | 1 |
| 5 | 30 | 6 | 4 | 1 |
| 6 | 40 | 8 | 5 | 1 |
| 7 | 12 | 2 | 1 | 0 |
| 8 | 35 | 7 | 4 | 1 |

Create at least 20 records yourself.

### Requirements

1. Create your own dataset containing input features and actual results.
2. Convert the dataset into PyTorch tensors.
3. Set random seed using `torch.manual_seed(42)`.
4. Normalize all input features using Min-Max Normalization.
5. Create a neural network with input, hidden and output layers.
6. Initialize hidden layer weights and biases using `torch.rand()`.
7. Initialize output layer weights and biases using `torch.rand()`.
8. Perform forward propagation manually using PyTorch operations.
9. Apply Leaky ReLU activation in the hidden layer.
10. Apply Sigmoid activation in the output layer.
11. Display Sigmoid probabilities and final predicted outputs.

### Example of Expected Predictions

| Customer | Sigmoid Probability | Predicted Output |
|---|---:|---|
| 1 | 0.25 | 0 (Not Purchased) |
| 2 | 0.82 | 1 (Purchased) |
| 3 | 0.63 | 1 (Purchased) |
| 4 | 0.35 | 0 (Not Purchased) |

Use a threshold of 0.5:

- Probability >= 0.5 → 1 (Purchased)
- Probability < 0.5 → 0 (Not Purchased)

12. Display actual results alongside predicted outputs.

---

## Task 2: Predict Whether a Customer Will Subscribe to a Premium Membership

Create your own dataset containing at least 20 customer records.

### Input Features

1. Number of days the customer used the free service.
2. Number of times the customer used premium features or explored premium options.

### Target (Actual Result)

- 0 = Not Subscribed
- 1 = Subscribed

### Example Dataset

| Customer | Free Service Usage (Days) | Premium Feature Interactions | Actual Result |
|---|---:|---:|---:|
| 1 | 2 | 1 | 0 |
| 2 | 5 | 2 | 0 |
| 3 | 7 | 1 | 0 |
| 4 | 10 | 5 | 1 |
| 5 | 15 | 7 | 1 |
| 6 | 20 | 9 | 1 |
| 7 | 4 | 2 | 0 |
| 8 | 18 | 8 | 1 |

Create at least 20 records yourself.

### Requirements

1. Create your own dataset containing input features and actual results.
2. Convert the dataset into PyTorch tensors.
3. Set random seed using `torch.manual_seed(42)`.
4. Normalize both input features using Min-Max Normalization.
5. Create a neural network with input, hidden and output layers.
6. Initialize hidden layer weights and biases using `torch.rand()`.
7. Initialize output layer weights and biases using `torch.rand()`.
8. Set `requires_grad=True` for all weights and biases.
9. Perform forward propagation manually using PyTorch operations.
10. Apply Leaky ReLU activation in the hidden layer.
11. Apply Sigmoid activation in the output layer.
12. Display Sigmoid probabilities and final predicted outputs.
13. Display actual results alongside predicted outputs.
14. Calculate Binary Cross Entropy loss using `torch.nn.BCELoss()`.

---

## Task 3: Predict Whether a Student Will Get a Scholarship

Create your own dataset containing at least 20 student records.

### Input Features

1. Previous examination percentage.
2. Attendance percentage.

### Target (Actual Result)

- 0 = Not Eligible
- 1 = Eligible

### Example Dataset

| Student | Examination Percentage | Attendance (%) | Actual Result |
|---|---:|---:|---:|
| 1 | 35 | 45 | 0 |
| 2 | 40 | 50 | 0 |
| 3 | 45 | 55 | 0 |
| 4 | 50 | 60 | 0 |
| 5 | 65 | 75 | 1 |
| 6 | 70 | 80 | 1 |
| 7 | 85 | 90 | 1 |
| 8 | 90 | 95 | 1 |

Create at least 20 records yourself.

### Requirements

1. Create your own dataset containing input features and actual results.
2. Convert the dataset into PyTorch tensors.
3. Set random seed using `torch.manual_seed(42)`.
4. Normalize both input features using Min-Max Normalization.
5. Create a neural network with input, hidden and output layers.
6. Initialize hidden layer weights and biases using `torch.rand()`.
7. Initialize output layer weights and biases using `torch.rand()`.
8. Set `requires_grad=True` for all weights and biases.
9. Perform forward propagation manually using PyTorch operations.
10. Apply Leaky ReLU activation in the hidden layer.
11. Apply Sigmoid activation in the output layer.
12. Display Sigmoid probabilities and final predicted outputs.

### Example of Expected Predictions

| Student | Sigmoid Probability | Predicted Output |
|---|---:|---|
| 1 | 0.25 | 0 (Not Eligible) |
| 2 | 0.82 | 1 (Eligible) |
| 3 | 0.63 | 1 (Eligible) |
| 4 | 0.35 | 0 (Not Eligible) |

Use a threshold of 0.5:

- Probability >= 0.5 → 1 (Eligible)
- Probability < 0.5 → 0 (Not Eligible)

13. Display actual results alongside predicted outputs.
14. Calculate Binary Cross Entropy loss using both methods.

**Method 1:**

```python
loss = torch.nn.functional.binary_cross_entropy(
    predictions,
    target_data
)

print("Loss:", loss.item())
```

**Method 2:**

```python
loss_function = torch.nn.BCELoss()

loss = loss_function(
    predictions,
    target_data
)

print("Loss:", loss.item())
```

15. Compare both loss values and check whether they are equal.

---

## Common Instructions

- Use PyTorch tensors and operations.
- Use `torch.manual_seed(42)`.
- Use `torch.rand()` for weight and bias initialization.
- Normalize input features using Min-Max Normalization.
- Use Leaky ReLU in the hidden layer.
- Use Sigmoid in the output layer.
- Implement forward propagation manually.
- Do not use `torch.nn.Linear`.
- Do not use predefined neural network models.
- Do not implement backpropagation.
- Do not use an optimizer.
- Do not update weights or biases.

### Important

For all three tasks, display:

1. Actual results from your dataset.
2. Sigmoid probabilities (values between 0 and 1).
3. Final predicted outputs (0 or 1).

For Tasks 2 and 3, also calculate Binary Cross Entropy loss using the actual results and predicted probabilities.