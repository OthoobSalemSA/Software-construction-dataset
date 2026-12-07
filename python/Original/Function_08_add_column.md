source : https://github.com/vaexio/vaex/blob/a45b672f8287afca2ada8e36b74b604b9b28dd85/packages/vaex-core/vaex/dataframe.py#L2737-L2758

```python
def add_column(self, name, f_or_array):
    """Add an in memory array as a column."""
    if isinstance(f_or_array, (np.ndarray, Column)):
        data = ar = f_or_array
        # it can be None when we have an 'empty' DataFrameArrays
        if self._length_original is None:
            self._length_unfiltered = _len(data)
            self._length_original = _len(data)
            self._index_end = self._length_unfiltered
        if _len(ar) != self.length_original():
            if self.filtered:
                # give a better warning to avoid confusion
                if len(self) == len(ar):
                    raise ValueError("Array is of length %s, while the length of the DataFrame is %s due to the filtering, the (unfiltered) length is %s." % (len(ar), len(self), self.length_unfiltered()))
            raise ValueError("array is of length %s, while the length of the DataFrame is %s" % (len(ar), self.length_original()))
        # assert self.length_unfiltered() == len(data), "columns should be of equal length, length should be %d, while it is %d" % ( self.length_unfiltered(), len(data))
        self.columns[name] = f_or_array
        if name not in self.column_names:
            self.column_names.append(name)
    else:
        raise ValueError("functions not yet implemented")
    self._save_assign_expression(name, Expression(self, name))
```

<details>
<summary>Source notice and license</summary>

Source file header

```text
# -*- coding: utf-8 -*-
```

[CodeSearchNet Python test record](https://huggingface.co/datasets/code-search-net/code_search_net/viewer/python/test?row=3170)

[License at the source revision](https://github.com/vaexio/vaex/blob/a45b672f8287afca2ada8e36b74b604b9b28dd85/packages/vaex-core/LICENSE.txt)

```text
The MIT License (MIT)

Copyright (c) 2015, Maarten A. Breddels

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

=========================================================================
This project includes code from unilib

Home page: https://github.com/ufal/unilib/
License: https://www.mozilla.org/en-US/MPL/2.0/
```

</details>
