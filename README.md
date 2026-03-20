# Mean-Variance-Standard Deviation Calculator

A **freeCodeCamp – Data Analysis with Python** certification project.

## Overview

The `calculate()` function accepts a list of **9 numbers**, reshapes it into a
**3 × 3 NumPy matrix**, and returns a dictionary of six statistics computed
along **axis 0** (columns), **axis 1** (rows), and across the **flattened**
matrix.

| Statistic | Key in dict |
|---|---|
| Mean | `'mean'` |
| Variance | `'variance'` |
| Standard deviation | `'standard deviation'` |
| Maximum | `'max'` |
| Minimum | `'min'` |
| Sum | `'sum'` |

Each value in the dictionary is a list of three items:
`[axis-0 result, axis-1 result, flattened result]`

## Requirements

- Python 3.8+
- NumPy

Install dependencies:

```bash
pip install numpy
```

## Usage

```python
from mean_var_std import calculate

result = calculate([0, 1, 2, 3, 4, 5, 6, 7, 8])
print(result)
```

**Output:**

```python
{
  'mean':               [[3.0, 4.0, 5.0], [1.0, 4.0, 7.0], 4.0],
  'variance':           [[6.0, 6.0, 6.0], [0.6666666666666666, 0.6666666666666666, 0.6666666666666666], 6.666666666666667],
  'standard deviation': [[2.449489742783178, 2.449489742783178, 2.449489742783178], [0.816496580927726, 0.816496580927726, 0.816496580927726], 2.581988897471611],
  'max':                [[6, 7, 8], [2, 5, 8], 8],
  'min':                [[0, 1, 2], [0, 3, 6], 0],
  'sum':                [[9, 12, 15], [3, 12, 21], 36]
}
```

## Running the demo

```bash
python main.py
```

`main.py` exercises eight test cases, including edge cases (all-same values,
all zeros, negative numbers) and error handling.

## Error handling

Passing a list with fewer or more than 9 elements raises a `ValueError`:

```python
calculate([1, 2, 3])
# ValueError: List must contain nine numbers.
```

## Project structure

```
.
├── mean_var_std.py   # Core logic
├── main.py           # Manual test runner
└── README.md
```

## Built with

- [Python](https://www.python.org/)
- [NumPy](https://numpy.org/)

## License

MIT
