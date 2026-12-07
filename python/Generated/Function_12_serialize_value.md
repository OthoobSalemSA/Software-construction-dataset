```python
def serialize_value(value, ty):
    """Serialize a value into its string representation based on the specified type.

    Args:
        value: The value to serialize. If None, a type-specific default is used.
        ty: The data type (BOOLEAN, INTEGER, REAL, STRING, or UNIQUE_ID).

    Returns:
        A string representation of the value formatted according to its type.
    """
    ty = ty.upper()
    
    null_value = {
        'BOOLEAN'   : False,
        'INTEGER'   : 0,
        'REAL'      : 0.0,
        'STRING'    : '',
        'UNIQUE_ID' : 0
    }
    
    transfer_fn = {
        'BOOLEAN'     : lambda v: '%d' % int(v),
        'INTEGER'     : lambda v: '%d' % v,
        'REAL'        : lambda v: '%f' % v,
        'STRING'      : lambda v: "'%s'" % v.replace("'", "''"),
        'UNIQUE_ID'   : lambda v: '"%s"' % uuid.UUID(int=v)
    }

    if value is None:
        value = null_value[ty]
    
    return transfer_fn[ty](value)
```
