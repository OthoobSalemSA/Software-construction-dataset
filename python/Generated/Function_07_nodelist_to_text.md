```python
# Function 07: `nodelist_to_text`

```python
def nodelist_to_text(self, nodelist):
    """Convert a node list into plain text, applying configured text replacements.

    Args:
        nodelist: The list of nodes to convert into text.

    Returns:
        str: The processed text with replacements applied and inline math
        delimiters removed if keep_inline_math is disabled.
    """
    s = self._nodelistcontents_to_text(nodelist)

    for pattern, replacement in self.text_replacements:
        if (hasattr(pattern, 'sub')):
            s = pattern.sub(replacement, s)
        else:
            s = s.replace(pattern, replacement)

    if not self.keep_inline_math:
        s = s.replace('$', '');

    return s
```
```
