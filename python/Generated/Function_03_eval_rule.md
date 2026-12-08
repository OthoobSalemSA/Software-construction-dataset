```python
def eval_rule(self, name: str) -> Node:
    """Evaluate a named parsing rule and return its resulting node.

    Args:
        name (str): The name of the rule to evaluate.

    Returns:
        Node: The resulting node if evaluation succeeds; otherwise, the falsy evaluation result.

    Raises:
        Exception: If the specified rule is unknown.
    """

    n = Node()
    id_n = id(n)
    self.rule_nodes['_'] = n
    self.id_cache[id_n] = '_'

    if name not in self.__class__._rules:
        self.diagnostic.notify(
            error.Severity.ERROR,
            "Unknown rule : %s" % name,
            error.LocationInfo.from_stream(self._stream, is_error=True)
        )
        raise self.diagnostic
    self._lastRule = name
    rule_to_eval = self.__class__._rules[name]

    res = rule_to_eval(self)
    if res:
        res = self.rule_nodes['_']
    return res
```
