# Regression and Classification Loss Functions
 
# Question 1: Regression (Student Marks Prediction)
 
## Problem Statement
 
You are developing a Student Performance Prediction System. Build a neural network in PyTorch that predicts a student's upcoming examination marks from their study habits and previous performance.
 
## Dataset
 
| Feature | Description |
|---|---|
| `study_hours` | Daily study hours |
| `attendance` | Attendance percentage |
| `previous_marks` | Previous examination marks |
| `actual_marks` | Actual upcoming examination marks (target) |
 
```python
student_data = [
    {"study_hours": 1, "attendance": 35, "previous_marks": 20, "actual_marks": 25},
    {"study_hours": 2, "attendance": 40, "previous_marks": 25, "actual_marks": 30},
    {"study_hours": 3, "attendance": 45, "previous_marks": 30, "actual_marks": 35},
    {"study_hours": 4, "attendance": 55, "previous_marks": 40, "actual_marks": 45},
    {"study_hours": 5, "attendance": 60, "previous_marks": 50, "actual_marks": 55},
    {"study_hours": 6, "attendance": 70, "previous_marks": 60, "actual_marks": 65},
    {"study_hours": 7, "attendance": 80, "previous_marks": 70, "actual_marks": 76},
    {"study_hours": 1, "attendance": 30, "previous_marks": 18, "actual_marks": 22},
    {"study_hours": 2, "attendance": 45, "previous_marks": 28, "actual_marks": 33},
    {"study_hours": 3, "attendance": 50, "previous_marks": 35, "actual_marks": 40},
    {"study_hours": 4, "attendance": 60, "previous_marks": 42, "actual_marks": 48},
    {"study_hours": 5, "attendance": 65, "previous_marks": 52, "actual_marks": 58},
    {"study_hours": 6, "attendance": 75, "previous_marks": 65, "actual_marks": 72},
    {"study_hours": 7, "attendance": 90, "previous_marks": 80, "actual_marks": 86},
    {"study_hours": 2, "attendance": 35, "previous_marks": 22, "actual_marks": 26},
    {"study_hours": 3, "attendance": 48, "previous_marks": 32, "actual_marks": 37},
    {"study_hours": 4, "attendance": 55, "previous_marks": 45, "actual_marks": 50},
    {"study_hours": 5, "attendance": 68, "previous_marks": 55, "actual_marks": 62},
    {"study_hours": 6, "attendance": 78, "previous_marks": 68, "actual_marks": 74},
    {"study_hours": 7, "attendance": 85, "previous_marks": 75, "actual_marks": 82}
]
```
 
## Tasks
 
### Task 1: Dataset Preparation
 
- Use `study_hours`, `attendance` and `previous_marks` as input features.
- Use `actual_marks` as the target.
- Convert inputs and targets into PyTorch tensors.
- Normalize the input features.
 
### Task 2: Build the Neural Network
 
**Architecture:** 3 inputs → 3 hidden neurons (ReLU) → 1 output neuron
 
| Setting | Value |
|---|---|
| Initialization | `torch.rand()` |
| Optimizer | Adam |
| Learning rate | 0.01 |
| Epochs | 2000 |
 
### Task 3: Train with Three Loss Functions
 
Train the same network three separate times on the same dataset.
 
| Experiment | Loss function |
|---|---|
| 1 | `torch.nn.L1Loss()` (MAE) |
| 2 | `torch.nn.MSELoss()` |
| 3 | `torch.nn.HuberLoss()` |
 
For a fair comparison, start each experiment with a **fresh model and optimizer, using identical initial weights and biases**.
 
In each experiment:
 
- Calculate the overall loss.
- Perform backpropagation and update the weights and biases.
- Display the training loss every 200 epochs.
- Display the final prediction and individual loss for every student.
 
### Task 4: Display Final Results
 
Expected output format (repeat for MSE and Huber):
 
```text
REGRESSION RESULTS
 
Experiment: MAE Loss
 
Student 1
----------------------------
Study Hours: 1
Attendance: 35%
Previous Marks: 20
 
Predicted Marks: XX.XX
Actual Marks: 25.00
Individual Loss: XX.XX
 
...
 
Overall MAE Loss: XX.XX
```
 
### Task 5: Compare the Loss Functions
 
MAE, MSE and Huber are measured on different scales, so their training loss values cannot be compared directly. To compare the three models, also calculate the MAE and MSE of each model's final predictions.
 
| Model trained with | Final training loss | MAE of predictions | MSE of predictions |
|---|---|---|---|
| MAE | | | |
| MSE | | | |
| Huber | | | |
 
Answer these questions:
 
1. Which loss function gives the lowest training loss? Is this a fair way to choose a model?
2. Why does MSE penalize large errors more?
3. How does Huber Loss differ from MSE?
4. Why can MAE be less sensitive to outliers?
5. Does the lowest numerical loss always mean the best model?
 
---
 
# Question 2: Binary Classification (Pass/Fail Prediction)
 
## Problem Statement
 
A college wants an AI-based system to predict whether a student will pass or fail. Build a neural network that makes this prediction from the student's academic performance.
 
## Dataset
 
| Feature | Description |
|---|---|
| `study_hours` | Daily study hours |
| `attendance` | Attendance percentage |
| `previous_marks` | Previous exam marks |
| `result` | Final result (target): 0 = Fail, 1 = Pass |
 
```python
student_data = [
    {"study_hours": 1, "attendance": 25, "previous_marks": 15, "result": 0},
    {"study_hours": 2, "attendance": 35, "previous_marks": 20, "result": 0},
    {"study_hours": 3, "attendance": 40, "previous_marks": 30, "result": 0},
    {"study_hours": 2, "attendance": 30, "previous_marks": 25, "result": 0},
    {"study_hours": 3, "attendance": 45, "previous_marks": 35, "result": 0},
    {"study_hours": 4, "attendance": 55, "previous_marks": 40, "result": 1},
    {"study_hours": 5, "attendance": 65, "previous_marks": 50, "result": 1},
    {"study_hours": 6, "attendance": 75, "previous_marks": 60, "result": 1},
    {"study_hours": 7, "attendance": 85, "previous_marks": 75, "result": 1},
    {"study_hours": 5, "attendance": 70, "previous_marks": 55, "result": 1},
    {"study_hours": 2, "attendance": 38, "previous_marks": 22, "result": 0},
    {"study_hours": 4, "attendance": 60, "previous_marks": 48, "result": 1},
    {"study_hours": 6, "attendance": 80, "previous_marks": 68, "result": 1},
    {"study_hours": 3, "attendance": 50, "previous_marks": 38, "result": 0},
    {"study_hours": 7, "attendance": 90, "previous_marks": 82, "result": 1}
]
```
 
## Tasks
 
### Task 1: Dataset Preparation
 
- Use the three features as inputs and `result` as the target.
- Convert the data into PyTorch tensors.
- Normalize the input features.
 
### Task 2: Build the Neural Network
 
**Architecture:** 3 inputs → 3 hidden neurons (ReLU) → 1 output neuron (Sigmoid)
 
| Setting | Value |
|---|---|
| Initialization | `torch.rand()` |
| Loss function | `torch.nn.BCELoss()` |
| Optimizer | Adam |
| Learning rate | 0.01 |
| Epochs | 2000 |
 
### Task 3: Train the Model
 
- Perform forward propagation.
- Calculate the BCE loss.
- Perform backpropagation and update the weights and biases.
- Display the training loss every 200 epochs.
 
### Task 4: Predict Student Results
 
Use a threshold of 0.5:
 
- Probability ≥ 0.5 → **Pass**
- Probability < 0.5 → **Fail**
 
Expected output format:
 
```text
BINARY CLASSIFICATION RESULTS
 
Student 1
----------------------------
Study Hours: 1
Attendance: 25%
Previous Marks: 15
 
Pass Probability: XX.XX%
Predicted Result: Fail
Actual Result: Fail
 
...
 
Overall BCE Loss: XX.XX
```
 
### Task 5: Answer These Questions
 
1. Why do we use Sigmoid in binary classification?
2. Why does BCE require probability predictions?
3. Why do we use 0.5 as a threshold?
4. What happens if the model predicts 0.90 for a student whose actual result is Fail?
5. Why is this a classification problem and not a regression problem?
 
---
 
# Question 3: Multi-class Classification (Performance Category)
 
## Problem Statement
 
A college wants to classify students into Low, Medium or High performance categories. Build a neural network that predicts each student's category.
 
## Dataset
 
| Feature | Description |
|---|---|
| `study_hours` | Daily study hours |
| `attendance` | Attendance percentage |
| `previous_marks` | Previous examination marks |
| `performance` | Category (target): 0 = Low, 1 = Medium, 2 = High |
 
```python
student_data = [
    {"study_hours": 1, "attendance": 25, "previous_marks": 15, "performance": 0},
    {"study_hours": 2, "attendance": 35, "previous_marks": 25, "performance": 0},
    {"study_hours": 3, "attendance": 40, "previous_marks": 30, "performance": 0},
    {"study_hours": 2, "attendance": 45, "previous_marks": 28, "performance": 0},
    {"study_hours": 3, "attendance": 50, "previous_marks": 35, "performance": 1},
    {"study_hours": 4, "attendance": 55, "previous_marks": 45, "performance": 1},
    {"study_hours": 5, "attendance": 65, "previous_marks": 55, "performance": 1},
    {"study_hours": 4, "attendance": 60, "previous_marks": 50, "performance": 1},
    {"study_hours": 5, "attendance": 70, "previous_marks": 60, "performance": 1},
    {"study_hours": 6, "attendance": 75, "previous_marks": 70, "performance": 2},
    {"study_hours": 7, "attendance": 85, "previous_marks": 80, "performance": 2},
    {"study_hours": 6, "attendance": 80, "previous_marks": 75, "performance": 2},
    {"study_hours": 7, "attendance": 90, "previous_marks": 90, "performance": 2},
    {"study_hours": 5, "attendance": 80, "previous_marks": 72, "performance": 2},
    {"study_hours": 3, "attendance": 55, "previous_marks": 40, "performance": 1}
]
```
 
## Tasks
 
### Task 1: Dataset Preparation
 
- Use `study_hours`, `attendance` and `previous_marks` as inputs.
- Use `performance` as the target.
- Convert inputs and targets into PyTorch tensors.
- Normalize the input features.
- Make sure the target labels use the `torch.long` datatype.
 
### Task 2: Build the Neural Network
 
**Architecture:** 3 inputs → 3 hidden neurons (ReLU) → 3 output neurons (raw logits)
 
| Setting | Value |
|---|---|
| Initialization | `torch.rand()` |
| Loss function | `torch.nn.CrossEntropyLoss()` |
| Optimizer | Adam |
| Learning rate | 0.01 |
| Epochs | 2000 |
 
### Task 3: Train the Model
 
- Perform forward propagation.
- Calculate the CCE loss.
- Perform backpropagation and update the weights and biases.
- Display the training loss every 200 epochs.
 
> **Important:** Do not apply Softmax before `CrossEntropyLoss()`. It expects raw logits.
 
### Task 4: Predict Performance Categories
 
Use `torch.argmax()` to select the category with the highest output score.
 
Expected output format:
 
```text
MULTI-CLASS CLASSIFICATION RESULTS
 
Student 1
----------------------------
Study Hours: 1
Attendance: 25%
Previous Marks: 15
 
Predicted Category: Low
Actual Category: Low
 
...
 
Overall CCE Loss: XX.XX
```
 