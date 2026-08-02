## Expression Evaluator

A lightweight, safe mathematical expression evaluator built using Python's `ast` module. This tool allows for the evaluation of arithmetic expressions without the security risks associated with the built-in `eval()` function.

### Features
- **Safe Evaluation**: Uses Abstract Syntax Trees (AST) to process only allowed nodes.
- **Arithmetic Support**: Handles addition, subtraction, multiplication, division, and exponentiation.
- **Unary Operator Support**: Supports negative numbers (e.g., `-5`).

### Supported Operators
| Operator | Description |
| :--- | :--- |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `^` or `**` | Exponentiation |

### Usage

```python
from expression_evaluator import eval_expr

result = eval_expr("2 + 3 * 4")
print(result) # Output: 14
```

### Requirements
- Python 3.x
