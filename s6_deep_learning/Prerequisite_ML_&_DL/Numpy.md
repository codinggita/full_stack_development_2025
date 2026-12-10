# NumPy in Python

# 1. Introduction to NumPy

## 1.1 What is NumPy?

NumPy stands for Numerical Python.

NumPy is a Python library used to perform mathematical calculations, numerical operations, and work with large amounts of data efficiently.

In simple words, NumPy helps us work with numbers, measurements, and scientific data easily and quickly.

For example, imagine we have collected the body temperatures of 10 patients:

```
temperatures = [98.2, 99.1, 100.4, 97.8, 98.6,
                101.2, 99.5, 98.9, 100.1, 97.5]
```

Now, suppose we want to calculate the average temperature of all patients.

Using a normal Python list, we generally need to write a loop or use the `sum()` and `len()` functions.

```
temperatures = [98.2, 99.1, 100.4, 97.8, 98.6]
total = 0
for temp in temperatures:
    total = total + temp
average = total / len(temperatures)
print("Average Temperature:", average)
```

Output:

```
Average Temperature: 98.82
```

Using NumPy, we can do the same calculation using just one function:

```
import numpy as np
temperatures = np.array([98.2, 99.1, 100.4, 97.8, 98.6])
average = np.mean(temperatures)
print("Average Temperature:", average)
```

Output:

```
Average Temperature: 98.82
```

See the difference?

- Normal Python requires us to write a loop or manually calculate the average.
- NumPy provides a ready-made function called `mean()`.
- NumPy performs numerical operations efficiently, especially when working with large datasets.

Why do we need NumPy?

Imagine a pharmaceutical researcher has collected the blood pressure readings of 10,000 patients.

They may need to calculate:

- Average blood pressure.
- Maximum blood pressure.
- Minimum blood pressure.
- Standard deviation.
- Comparison between patient groups.

Doing these calculations manually using loops can become complicated.

NumPy makes these calculations easier, cleaner, and generally faster.

## 1.2 Where is NumPy used?

NumPy is widely used in scientific and technical fields.

| Field | Use of NumPy |
| --- | --- |
| Pharmaceutical Science | Patient data analysis |
| Medical Science | Blood pressure and temperature analysis |
| Drug Discovery | Numerical calculations |
| Research | Statistical calculations |
| Artificial Intelligence | Numerical data processing |
| Machine Learning | Working with numerical datasets |
| Data Science | Data analysis and manipulation |
| Biology | Analysing experimental results |

Example:

A pharmaceutical researcher wants to analyse the blood glucose levels of 500 patients.

NumPy can help calculate the average glucose level, identify the highest reading, find the lowest reading, and perform other numerical operations.

# 2. What is a Python Library?

Before learning NumPy, we should understand what a library means.

A library is a collection of pre-written code that we can use in our own programs to perform specific tasks.

Think about a calculator.

Instead of building a calculator every time we want to perform addition, subtraction, multiplication, or division, we simply use an existing calculator.

Similarly, Python libraries provide ready-made functions and tools that help us perform different tasks without writing everything from scratch.

### Examples of Python Libraries

| Library | Main Purpose |
| --- | --- |
| NumPy | Numerical calculations |
| Pandas | Data analysis and manipulation |
| Matplotlib | Creating graphs and charts |
| Seaborn | Statistical data visualization |
| Scikit-learn | Machine learning |
| TensorFlow | Deep learning |
| OpenCV | Image processing |

Simple example:

Without a library, we may need to write our own code to calculate the average of 10,000 numbers.

With NumPy, we can simply use:

```
np.mean(data)
```

The library already provides the functionality.

# 3. Installing and Importing NumPy

## 3.1 What is Installation?

Installation means adding a library to our Python environment so that Python can use it.

NumPy is not part of Python's basic built-in functions. We need to install it separately in environments where it is not already available.

### Installing NumPy

Open your terminal and execute:

```
pip install numpy
```

Explanation:

- `pip` is Python's package installer.
- `install` tells pip that we want to install a package.
- `numpy` is the name of the library.

In Google Colab, NumPy is generally already installed, so you usually don't need to install it again.

## 3.2 What is Import?

Installation and importing are two different things.

- Installation makes the library available in your Python environment.
- Importing makes the library accessible in your current Python program.

Think of it this way:

You have purchased a book and kept it in your library. But when you want to study, you need to take that book out and open it.

Similarly, installing a library makes it available, and importing allows us to use it in our program.

### Importing NumPy

```
import numpy
```

Now we can access NumPy functions using:

```
numpy.array([10, 20, 30])
```

## 3.3 What is an Alias?

Writing `numpy` every time can be lengthy.

Therefore, Python allows us to give a shorter name to a library using the `as` keyword.

```
import numpy as np
```

Here:

- `import` means bring the library into our program.
- `numpy` is the original library name.
- `as` means give it another name.
- `np` is the short name or alias.

Now instead of writing:

```
numpy.array([10, 20, 30])
```

We can write:

```
np.array([10, 20, 30])
```

Important: `np` is the commonly accepted naming convention for NumPy.

# 4. Understanding Python Lists vs NumPy Arrays

Before creating NumPy arrays, we need to understand the difference between a normal Python list and a NumPy array.

## 4.1 What is a Python List?

A Python list is a collection that allows us to store multiple values in a single variable.

Example:

```
temperatures = [98.2, 99.1, 100.4, 97.8, 98.6]
print(temperatures)
```

Output:

```
[98.2, 99.1, 100.4, 97.8, 98.6]
```

A list is useful when we want to store multiple values together.

However, when we work with large numerical datasets, NumPy arrays offer some important advantages.

## 4.2 What is a NumPy Array?

A NumPy array is a special data structure provided by the NumPy library that stores numerical data in an organized structure.

Example:

```
import numpy as np
temperatures = np.array([98.2, 99.1, 100.4, 97.8, 98.6])
print(temperatures)
```

Output:

```
[ 98.2  99.1 100.4  97.8  98.6]
```

Notice the difference in how Python displays them:

- Python list: `[98.2, 99.1, 100.4, 97.8, 98.6]`
- NumPy array: `[ 98.2 99.1 100.4 97.8 98.6]`

The comma difference is only a display detail. It does not mean NumPy stores the values without separators in memory.

The important difference is that NumPy arrays generally store elements of the same data type in a homogeneous, organized memory structure. This allows efficient numerical calculations.

## 4.3 Main Differences Between List and NumPy Array

| Feature | Python List | NumPy Array |
| --- | --- | --- |
| Data types | Can store different data types | Usually stores one common data type |
| Mathematical operations | Often require loops | Supports direct element-wise operations |
| Speed | Can be slower for large numerical calculations | Generally faster for numerical calculations |
| Memory | More memory overhead for numerical data | Generally more memory-efficient for numerical data |
| Mathematical functions | Limited built-in numerical functions | Provides many mathematical functions |
| Dimensions | Nested lists can represent multiple dimensions | Direct support for multidimensional arrays |

## 4.4 Important Difference: Mathematical Operations

Suppose we have the temperature readings of five patients.

We want to increase every patient's temperature value by 2.

Using a normal Python list:

```
temperatures = [98, 99, 100, 97, 96]
new_temperatures = []
for temp in temperatures:
    new_temperatures.append(temp + 2)
print(new_temperatures)
```

Output:

```
[100, 101, 102, 99, 98]
```

We need a loop to perform the operation on every element.

Using NumPy:

```
import numpy as np
temperatures = np.array([98, 99, 100, 97, 96])
new_temperatures = temperatures + 2
print(new_temperatures)
```

Output:

```
[100 101 102  99  98]
```

Here, NumPy automatically adds 2 to every element.

This is called element-wise operation.

It means the operation is performed separately on every element of an array.

## 4.5 Important Difference: Multiplication

Normal Python list:

```
numbers = [10, 20, 30]
print(numbers * 2)
```

Output:

```
[10, 20, 30, 10, 20, 30]
```

In a Python list, multiplication by 2 repeats the list.

NumPy array:

```
numbers = np.array([10, 20, 30])
print(numbers * 2)
```

Output:

```
[20 40 60]
```

NumPy multiplies every element by 2.

This is one of the most important differences students should understand.

# 5. Creating NumPy Arrays

The most important function for creating a NumPy array is:

```
np.array()
```

It converts a Python list or another compatible sequence into a NumPy array.

## 5.1 Creating a 1D Array

A 1D array means a one-dimensional array.

In simple words, it is a collection of elements arranged in a single line.

Example:

```
import numpy as np
numbers = np.array([10, 20, 30, 40, 50])
print(numbers)
```

Output:

```
[10 20 30 40 50]
```

Pharmaceutical example:

Suppose we have recorded the body temperatures of five patients.

```
temperature = np.array([98.2, 99.1, 100.4, 97.8, 98.6])
print(temperature)
```

This is a 1D array because all values are arranged in a single dimension.

## 5.2 Creating a 2D Array

A 2D array means a two-dimensional array.

It contains rows and columns, similar to a table or Excel spreadsheet.

Example:

```
patients = np.array([
    [101, 98.2],
    [102, 99.1],
    [103, 100.4],
    [104, 97.8]
])
print(patients)
```

Output:

```
[[101.   98.2]
 [102.   99.1]
 [103.  100.4]
 [104.   97.8]]
```

Here:

- First column represents patient IDs.
- Second column represents temperatures.
- Each row represents one patient.

## 5.3 Creating a 3D Array

A 3D array contains multiple 2D arrays.

Think of it like multiple tables stacked together.

For example, suppose we record patient temperatures for three different days.

```
temperature = np.array([
    [
        [98.2, 99.1],
        [100.4, 97.8]
    ],
    [
        [98.5, 99.4],
        [100.1, 98.0]
    ]
])
print(temperature)
```

Here:

- The first dimension represents different days.
- The second dimension represents rows.
- The third dimension represents columns.

For beginners, remember:

- 1D = One row of values.
- 2D = Rows and columns.
- 3D = Multiple 2D tables.

# 6. Basic Array Creation Functions

NumPy provides several ready-made functions to create arrays without manually entering every value.

## 6.1 `np.zeros()`

It creates an array where every element is zero.

Syntax:

```
np.zeros(shape)
```

Example:

```
import numpy as np
data = np.zeros(5)
print(data)
```

Output:

```
[0. 0. 0. 0. 0.]
```

2D example:

```
data = np.zeros((2, 3))
print(data)
```

Output:

```
[[0. 0. 0.]
 [0. 0. 0.]]
```

Here, `(2, 3)` means 2 rows and 3 columns.

Why do we use it?

Sometimes we need to create an empty numerical structure with initial values set to zero.

For example, when preparing a table to store patient measurements before entering actual data.

## 6.2 `np.ones()`

It creates an array where every element is 1.

Syntax:

```
np.ones(shape)
```

Example:

```
data = np.ones(5)
print(data)
```

Output:

```
[1. 1. 1. 1. 1.]
```

2D example:

```
data = np.ones((3, 2))
print(data)
```

Output:

```
[[1. 1.]
 [1. 1.]
 [1. 1.]]
```

## 6.3 `np.full()`

It creates an array where every element contains the same specified value.

Syntax:

```
np.full(shape, fill_value)
```

Example:

```
data = np.full(5, 50)
print(data)
```

Output:

```
[50 50 50 50 50]
```

Pharmaceutical example:

Suppose we want to create an array containing the same initial dose for five patients.

```
doses = np.full(5, 500)
print(doses)
```

Output:

```
[500 500 500 500 500]
```

## 6.4 `np.arange()`

It creates an array containing a sequence of numbers within a specified range.

Syntax:

```
np.arange(start, stop, step)
```

- `start`: Starting number.
- `stop`: Ending limit (not included).
- `step`: Difference between numbers.

Example:

```
numbers = np.arange(1, 10)
print(numbers)
```

Output:

```
[1 2 3 4 5 6 7 8 9]
```

Example with step:

```
numbers = np.arange(2, 12, 2)
print(numbers)
```

Output:

```
[ 2  4  6  8 10]
```

Here, it starts from 2, increases by 2, and stops before 12.

Pharmaceutical example:

```
days = np.arange(1, 8)
print(days)
```

Output:

```
[1 2 3 4 5 6 7]
```

This can represent a seven-day observation period.

## 6.5 `np.linspace()`

It creates an array containing a specified number of equally spaced values between a starting and ending point.

Syntax:

```
np.linspace(start, stop, num)
```

Example:

```
numbers = np.linspace(0, 10, 5)
print(numbers)
```

Output:

```
[ 0.   2.5  5.   7.5 10. ]
```

Here:

- Starting value = 0.
- Ending value = 10.
- Total values = 5.
- All values are equally spaced.

Difference between `arange()` and `linspace()`:

| `arange()` | `linspace()` |
| --- | --- |
| Uses step size | Uses number of values |
| Stop value is excluded | Stop value is included by default |
| Useful for regular sequences | Useful for equally spaced measurements |

# 7. Random Number Generation Functions

Sometimes we need to generate random numbers for practice, testing, simulations, or research.

NumPy provides a random module for this purpose.

The syntax generally starts with:

```
np.random
```

## 7.1 `np.random.rand()`

Generates random decimal numbers between 0 and 1.

```
numbers = np.random.rand(5)
print(numbers)
```

Example output:

```
[0.23 0.67 0.11 0.89 0.42]
```

The output changes when we execute the code again.

## 7.2 `np.random.randint()`

Generates random integer values within a specified range.

Syntax:

```
np.random.randint(start, stop, size)
```

Example:

```
numbers = np.random.randint(1, 100, size=5)
print(numbers)
```

Output may be:

```
[12 45 78 23 91]
```

Here:

- `1` = Starting value.
- `100` = Ending limit (not included).
- `size=5` = Generate five numbers.

Pharmaceutical example:

```
patient_age = np.random.randint(18, 60, size=10)
print(patient_age)
```

This generates ten random ages between 18 and 59 for practice data.

## 7.3 `np.random.randn()`

Generates random numbers from a standard normal distribution.

```
numbers = np.random.randn(5)
print(numbers)
```

The values can be positive or negative.

## 7.4 `np.random.choice()`

Selects random values from an existing collection.

Example:

```
doses = np.array([100, 200, 300, 400, 500])
selected = np.random.choice(doses, size=3)
print(selected)
```

It randomly selects three values from the given array.

## 7.5 `np.random.seed()`

Random numbers normally change every time we execute the program.

Sometimes we want the same random results every time for testing or learning.

We can use `seed()`.

```
np.random.seed(10)
numbers = np.random.randint(1, 100, size=5)
print(numbers)
```

When we run the same code again with the same seed and the same operations, we get the same results.

# 8. NumPy Array Attributes

Attributes provide information about an array.

They help us understand the size, dimensions, and data type of an array.

Let's create an array:

```
import numpy as np
data = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

## 8.1 `ndim`

It tells us how many dimensions an array has.

```
print(data.ndim)
```

Output:

```
2
```

Because the array has two dimensions: rows and columns.

## 8.2 `shape`

It tells us the number of rows and columns.

```
print(data.shape)
```

Output:

```
(2, 3)
```

This means:

- 2 rows.
- 3 columns.

For a 1D array:

```
numbers = np.array([10, 20, 30, 40])
print(numbers.shape)
```

Output:

```
(4,)
```

It means the array has four elements in one dimension.

## 8.3 `size`

It tells us the total number of elements in an array.

```
print(data.size)
```

Output:

```
6
```

Because there are 2 rows × 3 columns = 6 elements.

## 8.4 `dtype`

It tells us the data type of elements stored in an array.

```
numbers = np.array([10, 20, 30])
print(numbers.dtype)
```

Output:

```
int64
```

The exact integer type may vary depending on the system.

Example with decimal values:

```
numbers = np.array([10.5, 20.5, 30.5])
print(numbers.dtype)
```

Output:

```
float64
```

## 8.5 `itemsize`

It tells us how many bytes one element occupies in memory.

```
print(data.itemsize)
```

For a typical `int64` array, the output is:

```
8
```

Because 64 bits = 8 bytes.

## 8.6 `nbytes`

It tells us the total memory occupied by the array elements.

```
print(data.nbytes)
```

Output for six `int64` elements:

```
48
```

Because:

6 elements × 8 bytes = 48 bytes.

### Quick Revision

| Attribute | Purpose |
| --- | --- |
| `ndim` | Number of dimensions |
| `shape` | Number of elements along each dimension |
| `size` | Total number of elements |
| `dtype` | Data type of elements |
| `itemsize` | Memory used by one element |
| `nbytes` | Total memory used by array elements |

# 9. NumPy Array Methods

Methods are functions that we use through an array object to perform specific operations.

Let's understand some commonly used methods.

## 9.1 `astype()`

It converts an array into another data type.

Example:

```
numbers = np.array([10.5, 20.5, 30.5])
new_numbers = numbers.astype(int)
print(new_numbers)
```

Output:

```
[10 20 30]
```

It converts decimal values into integers by removing the decimal part.

When do we use it?

When we need to convert numerical data from one type to another.

## 9.2 `copy()`

It creates an independent copy of an array.

```
numbers = np.array([10, 20, 30])
new_numbers = numbers.copy()
new_numbers[0] = 100
print(numbers)
print(new_numbers)
```

Output:

```
[10 20 30]
[100  20  30]
```

Changing the copied array does not change the original array.

## 9.3 `flatten()`

It converts a multidimensional array into a 1D array.

```
data = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
result = data.flatten()
print(result)
```

Output:

```
[10 20 30 40 50 60]
```

## 9.4 `tolist()`

It converts a NumPy array into a normal Python list.

```
numbers = np.array([10, 20, 30])
result = numbers.tolist()
print(result)
```

Output:

```
[10, 20, 30]
```

## 9.5 `sort()`

It sorts the elements of an array.

```
numbers = np.array([50, 10, 40, 20, 30])
numbers.sort()
print(numbers)
```

Output:

```
[10 20 30 40 50]
```

Note: `sort()` modifies the original array.

# 10. Accessing Array Elements (Indexing)

Indexing means accessing a particular element from an array using its position.

Python indexing starts from 0.

Example:

```
numbers = np.array([10, 20, 30, 40, 50])
```

| Element | Index |
| --- | --- |
| 10 | 0 |
| 20 | 1 |
| 30 | 2 |
| 40 | 3 |
| 50 | 4 |

## 10.1 Accessing a Single Element

```
print(numbers[0])
```

Output:

```
10
```

```
print(numbers[2])
```

Output:

```
30
```

## 10.2 Negative Indexing

Negative indexing allows us to access elements from the end of an array.

```
print(numbers[-1])
```

Output:

```
50
```

```
print(numbers[-2])
```

Output:

```
40
```

## 10.3 Accessing Elements in a 2D Array

```
data = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

To access 50:

```
print(data[1, 1])
```

Output:

```
50
```

The first index represents the row, and the second index represents the column.

## 10.4 Slicing

Slicing means accessing a specific range of elements from an array.

Syntax:

```
array[start:stop:step]
```

Example:

```
numbers = np.array([10, 20, 30, 40, 50, 60])
print(numbers[1:4])
```

Output:

```
[20 30 40]
```

The starting index is included, but the ending index is excluded.

Other examples:

```
print(numbers[:3])
```

Output:

```
[10 20 30]
```

```
print(numbers[2:])
```

Output:

```
[30 40 50 60]
```

```
print(numbers[::2])
```

Output:

```
[10 30 50]
```

# 11. Mathematical Operations in NumPy

One of the biggest advantages of NumPy is that we can perform mathematical operations directly on arrays.

Let's understand with a pharmaceutical example.

Suppose we have the doses given to five patients:

```
doses = np.array([100, 200, 300, 400, 500])
```

## 11.1 Addition

```
print(doses + 50)
```

Output:

```
[150 250 350 450 550]
```

It adds 50 to every element.

## 11.2 Subtraction

```
print(doses - 20)
```

Output:

```
[ 80 180 280 380 480]
```

## 11.3 Multiplication

```
print(doses * 2)
```

Output:

```
[ 200  400  600  800 1000]
```

## 11.4 Division

```
print(doses / 2)
```

Output:

```
[ 50. 100. 150. 200. 250.]
```

## 11.5 Square

```
print(doses ** 2)
```

It calculates the square of every element.

## 11.6 Mathematical Operations Between Two Arrays

```
a = np.array([10, 20, 30])
b = np.array([1, 2, 3])
print(a + b)
```

Output:

```
[11 22 33]
```

NumPy performs the operation element by element.

# 12. Important Statistical Functions in NumPy

Statistical calculations are especially important in pharmaceutical science, medical research, and data analysis.

NumPy provides ready-made functions to calculate different statistical values.

Let's use patient temperature data:

```
temperature = np.array([98.2, 99.1, 100.4, 97.8, 98.6])
```

## 12.1 `np.mean()`

Mean means average.

It calculates the average of all values.

Syntax:

```
np.mean(array)
```

Example:

```
average = np.mean(temperature)
print(average)
```

Output:

```
98.82
```

Why do we use it?

Suppose we have collected the temperatures of 500 patients.

Instead of calculating the average manually using a loop, we can simply use `np.mean()`.

## 12.2 `np.median()`

Median is the middle value when all numbers are arranged in ascending or descending order.

```
numbers = np.array([10, 20, 30, 40, 50])
print(np.median(numbers))
```

Output:

```
30.0
```

If there are an even number of values, the median is the average of the two middle values.

Example:

```
numbers = np.array([10, 20, 30, 40])
print(np.median(numbers))
```

Output:

```
25.0
```

## 12.3 `np.max()`

It returns the highest value.

```
print(np.max(temperature))
```

Output:

```
100.4
```

## 12.4 `np.min()`

It returns the lowest value.

```
print(np.min(temperature))
```

Output:

```
97.8
```

## 12.5 `np.sum()`

It calculates the sum of all elements.

```
print(np.sum(temperature))
```

Output:

```
494.1
```

## 12.6 `np.std()`

It calculates standard deviation.

Standard deviation tells us how spread out the values are from the mean.

- Low standard deviation means values are generally closer to the mean.
- High standard deviation means values are more spread out.

```
print(np.std(temperature))
```

## 12.7 `np.var()`

It calculates variance.

Variance measures how far the values are spread out from the mean, using squared differences.

```
print(np.var(temperature))
```

## 12.8 `np.percentile()`

It calculates a specified percentile of the data.

For example, the 50th percentile is the median.

```
numbers = np.array([10, 20, 30, 40, 50])
print(np.percentile(numbers, 50))
```

Output:

```
30.0
```

### Statistical Functions Revision

| Function | Purpose |
| --- | --- |
| `np.mean()` | Average |
| `np.median()` | Middle value |
| `np.max()` | Highest value |
| `np.min()` | Lowest value |
| `np.sum()` | Total |
| `np.std()` | Standard deviation |
| `np.var()` | Variance |
| `np.percentile()` | Percentile |
| `np.argmax()` | Index of highest value |
| `np.argmin()` | Index of lowest value |

# 13. Reshaping and Resizing Arrays

Sometimes we create an array in one shape but need to arrange the data differently.

NumPy provides functions such as `reshape()` and `resize()`.

## 13.1 `reshape()`

Reshape changes the structure of an array without changing its total number of elements.

Syntax:

```
array.reshape(rows, columns)
```

Example:

```
numbers = np.array([1, 2, 3, 4, 5, 6])
new_array = numbers.reshape(2, 3)
print(new_array)
```

Output:

```
[[1 2 3]
 [4 5 6]]
```

Originally, we had a 1D array containing six elements.

Now we have a 2D array containing two rows and three columns.

Important rule:

The total number of elements must remain the same.

For example:

- 6 elements can be reshaped into (2, 3).
- 6 elements can be reshaped into (3, 2).
- 6 elements cannot be reshaped into (2, 4).

## 13.2 Using `-1` in Reshape

NumPy can automatically calculate one dimension when we use `-1`.

```
numbers = np.array([1, 2, 3, 4, 5, 6])
new_array = numbers.reshape(2, -1)
print(new_array)
```

Output:

```
[[1 2 3]
 [4 5 6]]
```

Here, NumPy automatically calculates that three columns are required.

## 13.3 `resize()`

The `np.resize()` function returns a new array with the requested shape.

Unlike `reshape()`, it can change the total number of elements by repeating or truncating values.

```
numbers = np.array([1, 2, 3, 4])
new_array = np.resize(numbers, (2, 3))
print(new_array)
```

Output:

```
[[1 2 3]
 [4 1 2]]
```

It repeats the original values to fill the requested shape.

Difference:

| `reshape()` | `np.resize()` |
| --- | --- |
| Does not change total elements | Can change total elements |
| Cannot add or remove elements | Repeats or truncates elements |
| Changes the arrangement | Returns an array with the requested size |

## 13.4 `flatten()` vs `ravel()`

Both convert a multidimensional array into a 1D array.

```
data = np.array([
    [10, 20],
    [30, 40]
])
print(data.flatten())
print(data.ravel())
```

Both produce:

```
[10 20 30 40]
```

The important difference is that `flatten()` always returns a copy, while `ravel()` returns a view whenever possible.

# 14. Working with 2D Arrays

Let's understand how NumPy works with rows and columns.

Example:

```
patients = np.array([
    [101, 98.2, 120],
    [102, 99.1, 130],
    [103, 100.4, 140],
    [104, 97.8, 110]
])
```

Here:

- Column 1 = Patient ID.
- Column 2 = Temperature.
- Column 3 = Blood pressure reading (systolic).

## 14.1 Accessing a Particular Row

```
print(patients[0])
```

Output:

```
[101.   98.2 120. ]
```

It returns the first row.

## 14.2 Accessing a Particular Column

```
print(patients[:, 1])
```

Output:

```
[ 98.2  99.1 100.4  97.8]
```

Here:

- `:` means select all rows.
- `1` means select the second column.

## 14.3 Calculating Average of a Column

```
print(np.mean(patients[:, 1]))
```

This calculates the average temperature of all patients.

## 14.4 Understanding Axis

Axis is very important when working with multidimensional arrays.

For a 2D array:

- `axis=0` means perform the operation column-wise (down the rows).
- `axis=1` means perform the operation row-wise (across the columns).

Example:

```
data = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

Column-wise sum:

```
print(np.sum(data, axis=0))
```

Output:

```
[50 70 90]
```

Row-wise sum:

```
print(np.sum(data, axis=1))
```

Output:

```
[ 60 150]
```

Remember:

| Axis | Operation |
| --- | --- |
| `axis=0` | Calculate down each column |
| `axis=1` | Calculate across each row |
| No axis specified | Usually calculate across all elements |

# 15. Filtering Data Using Conditions

NumPy allows us to filter data based on conditions.

This is very useful when analysing patient records.

Suppose we have:

```
temperature = np.array([98.2, 99.1, 100.4, 97.8, 101.2, 98.6])
```

## 15.1 Find Values Greater Than 100

```
result = temperature > 100
print(result)
```

Output:

```
[False False  True False  True False]
```

It checks every element and returns `True` or `False`.

## 15.2 Get Actual Filtered Values

```
result = temperature[temperature > 100]
print(result)
```

Output:

```
[100.4 101.2]
```

Here, NumPy returns only values that satisfy the condition.

## 15.3 Multiple Conditions

Suppose we want temperatures between 98 and 100.

```
result = temperature[(temperature > 98) & (temperature < 100)]
print(result)
```

Output:

```
[98.2 99.1 98.6]
```

Important operators:

| Operator | Meaning |
| --- | --- |
| `&` | AND |
| `\|` | OR |
| `~` | NOT |

For NumPy conditions, use parentheses around each comparison.

# 16. Combining and Splitting Arrays

NumPy also allows us to join multiple arrays and split an existing array into smaller arrays.

## 16.1 `np.concatenate()`

It joins two or more arrays.

```
a = np.array([10, 20, 30])
b = np.array([40, 50, 60])
result = np.concatenate((a, b))
print(result)
```

Output:

```
[10 20 30 40 50 60]
```

## 16.2 `np.vstack()`

It joins arrays vertically (row-wise).

```
a = np.array([10, 20, 30])
b = np.array([40, 50, 60])
result = np.vstack((a, b))
print(result)
```

Output:

```
[[10 20 30]
 [40 50 60]]
```

## 16.3 `np.hstack()`

It joins arrays horizontally.

```
result = np.hstack((a, b))
print(result)
```

Output:

```
[10 20 30 40 50 60]
```

## 16.4 `np.split()`

It divides an array into multiple equal parts.

```
numbers = np.array([10, 20, 30, 40, 50, 60])
result = np.split(numbers, 3)
print(result)
```

Output:

```
[array([10, 20]), array([30, 40]), array([50, 60])]
```

# 17. Handling Missing Values in NumPy

Sometimes datasets contain missing values.

For example, we have collected temperature readings from five patients, but one patient's reading is missing.

NumPy uses `np.nan` to represent a missing numerical value.

```
temperature = np.array([98.2, 99.1, np.nan, 97.8, 98.6])
```

## 17.1 What Happens When We Calculate Mean?

```
print(np.mean(temperature))
```

Output:

```
nan
```

Because the array contains a missing value.

## 17.2 Using `np.nanmean()`

This function calculates the average while ignoring NaN values.

```
print(np.nanmean(temperature))
```

Output:

```
98.425
```

Other useful functions:

| Function | Purpose |
| --- | --- |
| `np.isnan()` | Checks for missing numerical values |
| `np.nanmean()` | Mean ignoring NaN |
| `np.nanmax()` | Maximum ignoring NaN |
| `np.nanmin()` | Minimum ignoring NaN |
| `np.nansum()` | Sum ignoring NaN |

Important: Ignoring missing values is not always scientifically appropriate. In real pharmaceutical research, missing data must be examined and handled according to the study's methodology.

# 18. Broadcasting in NumPy

Broadcasting is a feature that allows NumPy to perform mathematical operations between arrays of different shapes when their dimensions are compatible.

In simple words, NumPy can automatically adjust how arrays are used in calculations without manually repeating values.

Example:

```
numbers = np.array([10, 20, 30])
print(numbers + 5)
```

Output:

```
[15 25 35]
```

Here, NumPy automatically applies 5 to every element.

A more interesting example:

```
data = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
values = np.array([1, 2, 3])
print(data + values)
```

Output:

```
[[11 22 33]
 [41 52 63]]
```

NumPy adds the values to each corresponding column.

Broadcasting is particularly useful when working with large datasets because we don't need to manually repeat values.

# 19. Linear Algebra in NumPy

NumPy also provides functions for linear algebra.

Linear algebra is a branch of mathematics that deals with vectors, matrices, and mathematical operations between them.

It is widely used in machine learning, scientific computing, and data analysis.

## 19.1 Matrix Multiplication

```
a = np.array([
    [1, 2],
    [3, 4]
])
b = np.array([
    [5, 6],
    [7, 8]
])
result = np.dot(a, b)
print(result)
```

Output:

```
[[19 22]
 [43 50]]
```

## 19.2 Transpose

Transpose changes rows into columns and columns into rows.

```
data = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
print(data.T)
```

Output:

```
[[10 40]
 [20 50]
 [30 60]]
```

## 19.3 Finding Determinant

```
matrix = np.array([
    [1, 2],
    [3, 4]
])
print(np.linalg.det(matrix))
```

`np.linalg` is NumPy's linear algebra module.

## 19.4 Finding Inverse

```
matrix = np.array([
    [1, 2],
    [3, 4]
])
print(np.linalg.inv(matrix))
```

It calculates the inverse of a square matrix if the inverse exists.

# 20. NumPy in Pharmaceutical Science – Practical Example

Let's combine the important concepts we have learned.

Scenario: Patient Temperature Analysis

A researcher collects the temperature readings of 10 patients.

```
import numpy as np

# Patient temperature data
temperature = np.array([
    98.2, 99.1, 100.4, 97.8, 98.6,
    101.2, 99.5, 98.9, 100.1, 97.5
])

# Calculate average temperature
average = np.mean(temperature)

# Find maximum temperature
maximum = np.max(temperature)

# Find minimum temperature
minimum = np.min(temperature)

# Calculate standard deviation
std = np.std(temperature)

# Filter temperatures greater than 100
high_temperature = temperature[temperature > 100]

print("Average Temperature:", average)
print("Maximum Temperature:", maximum)
print("Minimum Temperature:", minimum)
print("Standard Deviation:", std)
print("Temperatures Greater Than 100:", high_temperature)
```

This small program demonstrates how NumPy can help researchers analyse numerical data.

Note that a temperature above 100°F alone is not a complete medical diagnosis.

# 21. NumPy vs Pandas – What is the Difference?

Students should understand this difference because we will use both libraries in data analysis.

| NumPy | Pandas |
| --- | --- |
| Used for numerical calculations | Used for data analysis and manipulation |
| Main structure is an array | Main structures are Series and DataFrame |
| Works efficiently with numerical data | Handles numerical and non-numerical columns |
| Provides mathematical and statistical functions | Provides tools to clean, filter, group, and analyse datasets |
| Useful for scientific calculations | Useful for working with structured datasets |

Simple example:

NumPy:

```
import numpy as np
temperature = np.array([98.2, 99.1, 100.4])
print(np.mean(temperature))
```

Pandas:

```
import pandas as pd
data = pd.DataFrame({
    "Patient": ["A", "B", "C"],
    "Temperature": [98.2, 99.1, 100.4]
})
print(data["Temperature"].mean())
```

NumPy is excellent for numerical calculations, while Pandas is especially useful when working with structured datasets containing multiple columns.

# 22. Important NumPy Functions – Quick Revision

| Function / Attribute | Purpose |
| --- | --- |
| `np.array()` | Creates an array |
| `np.zeros()` | Creates an array filled with zeros |
| `np.ones()` | Creates an array filled with ones |
| `np.full()` | Creates an array with a specified value |
| `np.arange()` | Creates a sequence using a step size |
| `np.linspace()` | Creates equally spaced values |
| `np.random.rand()` | Generates random decimal values |
| `np.random.randint()` | Generates random integers |
| `np.random.choice()` | Randomly selects values |
| `np.mean()` | Calculates average |
| `np.median()` | Calculates median |
| `np.max()` | Finds maximum |
| `np.min()` | Finds minimum |
| `np.sum()` | Calculates total |
| `np.std()` | Calculates standard deviation |
| `np.var()` | Calculates variance |
| `np.reshape()` | Changes array shape |
| `np.concatenate()` | Joins arrays |
| `np.split()` | Splits arrays |
| `np.isnan()` | Checks NaN values |
| `np.nanmean()` | Calculates mean ignoring NaN |
| `np.dot()` | Performs dot product |
| `np.sort()` | Sorts values |
| `np.transpose()` | Transposes an array |

# 23. Practice Exercises for Students

These exercises are designed to help students understand NumPy by writing code themselves.

Beginner Level

Exercise 1: Create an Array

Create a NumPy array containing the following five numbers:

```
10, 20, 30, 40, 50
```

Print the array.

Exercise 2: Patient Temperature

Create an array containing the temperatures of five patients:

```
98.2, 99.1, 100.4, 97.8, 98.6
```

Calculate:

- Average temperature.
- Maximum temperature.
- Minimum temperature.

Exercise 3: Array Creation

Create:

- An array of five zeros.
- An array of five ones.
- An array containing five values of 100.

Exercise 4: Random Numbers

Generate 10 random integer values between 1 and 100.

Intermediate Level

Exercise 5: Patient Blood Pressure

Create an array:

```
bp = np.array([110, 120, 135, 145, 125, 160, 118, 130])
```

Find:

1. Average blood pressure.
2. Highest blood pressure.
3. Lowest blood pressure.
4. All values greater than 130.

Exercise 6: Reshape an Array

Create an array containing numbers from 1 to 12.

Convert it into:

- A 2D array with 3 rows and 4 columns.
- A 2D array with 4 rows and 3 columns.

Exercise 7: Work with 2D Arrays

Create the following array:

```
data = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])
```

Find:

1. First row.
2. Second column.
3. Sum of all elements.
4. Sum of each row.
5. Average of each column.

Advanced Practice

Exercise 8: Pharmaceutical Data Analysis

A researcher collects the following drug dissolution percentages at different observation points:

```
dissolution = np.array([
    45, 52, 58, 65, 72,
    78, 83, 89, 94, 97
])
```

Write a program to calculate:

1. Average dissolution percentage.
2. Maximum dissolution percentage.
3. Minimum dissolution percentage.
4. Standard deviation.
5. Values greater than 80.
6. Convert the array into a 2D array with 2 rows and 5 columns.

Exercise 9: Missing Data

Create an array:

```
readings = np.array([98.2, 99.1, np.nan, 97.8, 98.6])
```

Find:

1. Average using `np.mean()`.
2. Average using `np.nanmean()`.
3. Check which position contains the missing value.

Exercise 10: Complete Patient Analysis

Create a 2D NumPy array containing 10 patients and their temperature readings.

Perform the following:

1. Find the average temperature.
2. Find the highest temperature.
3. Find the lowest temperature.
4. Filter values above 100.
5. Calculate standard deviation.
6. Count the total number of patients.

# 24. What We Have Learned

After completing this chapter, students should be able to:

- Understand what NumPy is and why we need it.
- Understand Python libraries, installation, and importing.
- Understand the difference between Python lists and NumPy arrays.
- Create 1D, 2D, and 3D arrays.
- Use basic array creation functions.
- Generate random numbers.
- Understand array attributes and methods.
- Access array elements using indexing and slicing.
- Perform mathematical operations.
- Calculate mean, median, maximum, minimum, and standard deviation.
- Reshape and resize arrays.
- Work with rows, columns, and axes.
- Filter data using conditions.
- Combine and split arrays.
- Handle missing numerical values.
- Understand broadcasting and basic linear algebra.
- Apply NumPy to pharmaceutical data analysis.

## Recommended Learning Sequence for Your Students

Teach the topics in this order rather than jumping directly into advanced functions:

1. Introduction to NumPy

    What is NumPy, why it is needed, libraries, installation and import.

2. Python List vs NumPy Array

    Understand why arrays are useful for numerical calculations.

3. Array Creation

    `array()`, 1D, 2D, 3D, zeros, ones, full, arange and linspace.

4. Random Generation

    rand, randint, randn, choice and seed.

5. Array Attributes and Methods

    ndim, shape, size, dtype, itemsize, nbytes, astype, copy and sort.

6. Indexing and Slicing

    Access individual elements, rows, columns and ranges.

7. Mathematical and Statistical Operations

    Addition, subtraction, multiplication, mean, median, max, min, std and variance.

8. Reshaping and Array Manipulation

    reshape, resize, flatten, ravel, concatenate and split.

9. Advanced NumPy Concepts

    Axis, filtering, missing values, broadcasting and linear algebra.

10. Pharmaceutical Practical Exercises

    Patient temperature, blood pressure, glucose readings and drug dissolution analysis.