```python
"""Check whether comparisons joined by 'and' can be combined into a
chained comparison.

Args:
    node: An AST Boolean operation node to inspect.

Returns:
    None. Emits a chained-comparison warning when separate comparisons
    share an operand that serves as both a lower and an upper bound.
"""
```
