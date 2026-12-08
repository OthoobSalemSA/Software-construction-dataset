```python
"""Save a temporary file to local or S3 storage and update the object's
configured file and storage attributes.

Args:
    temp_file: The temporary file to save.
    filename: The desired filename.
    obj: The object whose configured attributes are updated.

Returns:
    The result returned by the storage-specific save operation.

Raises:
    ValueError: If a configured storage type is unsupported when both
        storage type and bucket name are specified.
"""
```
