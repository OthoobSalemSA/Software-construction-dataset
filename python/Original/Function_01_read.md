source : https://github.com/google/brotli/blob/4b2b2d4f83ffeaac7708e44409fe34896a01a278/research/brotlidump.py#L62-L77

```python
def read(self, n):
    """Read n bits from the stream and return as an integer.
    Produces zero bits beyond the stream.
    >>> olleke.data[0]==27
    True
    >>> olleke.read(5)
    27

    >>> olleke
    BitStream(pos=0:5)
    """
    value = self.peek(n)
    self.pos += n
    if self.pos>len(self.data)*8:
        raise ValueError('Read past end of stream')
    return value
```

<details>
<summary>Source notice and license</summary>

The upstream module credits Jurjen N.E. Bos (2016).

Source file header

```text
#!python3
```

[License at the source revision](https://github.com/google/brotli/blob/4b2b2d4f83ffeaac7708e44409fe34896a01a278/LICENSE)

```text
Copyright (c) 2009, 2010, 2013-2016 by the Brotli Authors.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

</details>
