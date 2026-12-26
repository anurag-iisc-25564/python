# Python Fundamentals for Scientific Computing

These 11 Jupyter notebooks follow Part I of *Python Crash Course* by Eric Matthes. I use small engineering problems to explore how Python works, from inspecting bytecode to modelling springs and testing stress calculations.

[Start with Chapter 1](01_Getting-started.ipynb) · [Run the notebooks](#run-the-notebooks) · [Find the peak stress](#find-the-peak-stress)

## Chapter guide

| Chapter | What you'll practise |
| --- | --- |
| [01 · Getting started](01_Getting-started.ipynb) | Trace Python source code through parsing, compilation and bytecode. |
| [02 · Variables and data types](02_Variables-and-dataTypes.ipynb) | Clean material names, format measurements and explore floating-point precision. |
| [03 · Introducing lists](03_Introducing-list.ipynb) | Index, modify and sort readings while keeping track of the original order. |
| [04 · Working with lists](04_Working-with-lists.ipynb) | Pair data with `zip`, loop with `enumerate` and compare copying with aliasing. |
| [05 · Conditional statements](05_Conditional-statements.ipynb) | Validate inputs and filter values using Boolean expressions. |
| [06 · Dictionaries and sets](06_Dictionaries-and-sets.ipynb) | Map node IDs to displacements, find the critical node and identify unique values. |
| [07 · User input and while loops](07_User-inputs-and-while-loops.ipynb) | Calculate element length and collect material properties interactively. |
| [08 · Functions](08_Functons.ipynb) | Approximate derivatives with central differences and use closures to model materials. |
| [09 · Classes and object-oriented programming](09_Classes-and-Object-Oriented-Programming.ipynb) | Model linear and nonlinear springs and combine them into a parallel system. |
| [10 · Files and exceptions](10_Files-and-exceptions.ipynb) | Read CSV results, save simulation settings as JSON and handle missing files. |
| [11 · Testing your code](11_Testing-your-code.ipynb) | Use `unittest` to check tension, compression, combined loads and zero-area inputs. |

## Run the notebooks

1. Open the repository folder in JupyterLab or VS Code with the Jupyter extension.
2. Select a Python 3.14 kernel. The examples use only the Python standard library.
3. Start each notebook with a fresh kernel and run its cells in order.

**Chapter 7** pauses for input. Enter `q` at the material-name prompt in the final loop to finish.

**Chapter 10** rewrites the sample files in [chapter_10_data/](chapter_10_data/). Keep a separate copy if you want to preserve edits to those files.

## Find the peak stress

Which node has the highest stress? This example combines the dictionary lookup from Chapter 6 with the [CSV results](chapter_10_data/results.csv) from Chapter 10. Run it from the repository root.

```python
import csv

with open("chapter_10_data/results.csv", newline="", encoding="utf-8") as file:
    rows = csv.DictReader(file)
    stress = {int(row["Node"]): float(row["Stress"]) for row in rows}

node = max(stress, key=stress.get)
print(f"Node {node} has the highest stress: {stress[node]:g}")
```

```text
Node 103 has the highest stress: 310
```

The largest node ID is **104**, but its stress is only **180**. Passing `key=stress.get` tells `max` to compare the stress values and return the node ID associated with the highest one.
