source : https://github.com/mcs07/MolVS/blob/d815fe52d160abcecbcbf117e6437bf727dbd8ad/molvs/fragment.py#L157-L179

```python
def remove(self, mol):
    """Return the molecule with specified fragments removed.

    :param mol: The molecule to remove fragments from.
    :type mol: rdkit.Chem.rdchem.Mol
    :return: The molecule with fragments removed.
    :rtype: rdkit.Chem.rdchem.Mol
    """
    log.debug('Running FragmentRemover')
    # Iterate FragmentPatterns and remove matching fragments
    for frag in self.fragments:
        # If nothing is left or leave_last and only one fragment, end here
        if mol.GetNumAtoms() == 0 or (self.leave_last and len(Chem.GetMolFrags(mol)) <= 1):
            break
        # Apply removal for this FragmentPattern
        removed = Chem.DeleteSubstructs(mol, frag.smarts, onlyFrags=True)
        if not mol.GetNumAtoms() == removed.GetNumAtoms():
            log.info('Removed fragment: %s', frag.name)
        if self.leave_last and removed.GetNumAtoms() == 0:
            # All the remaining fragments match this pattern - leave them all
            break
        mol = removed
    return mol
```

<details>
<summary>Source notice and license</summary>

Source file header

```text
# -*- coding: utf-8 -*-
```

[CodeSearchNet Python test record](https://huggingface.co/datasets/code-search-net/code_search_net/viewer/python/test?row=10255)

[License at the source revision](https://github.com/mcs07/MolVS/blob/d815fe52d160abcecbcbf117e6437bf727dbd8ad/LICENSE)

```text
The MIT License

Copyright 2019 Matt Swain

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
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

</details>
