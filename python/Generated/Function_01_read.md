```python
def read(self, n):
    """Read n bits from the stream and advance the current position.

    Args:
        n (int): Number of bits to read.

    Returns:
        The value of the bits read.

    Raises:
        ValueError: If the read extends beyond the end of the stream.
    """
    value = self.peek(n)
    self.pos += n
    if self.pos>len(self.data)*8:
        raise ValueError('Read past end of stream')
    return value
```
