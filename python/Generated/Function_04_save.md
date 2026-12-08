```python
def save(self, temp_file, filename, obj):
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

    if not (self.storage_type and self.bucket_name):
        ret = self._save_local(temp_file, filename, obj)
    else:
        if self.storage_type != 's3':
            raise ValueError('Storage type "%s" is invalid, the only supported storage type (apart from default local storage) is s3.' % self.storage_type)

        ret = self._save_s3(temp_file, filename, obj)

    if self.field_name:
        setattr(obj, self.field_name, ret)

    if self.storage_type == 's3':
        if self.storage_type_field:
            setattr(obj, self.storage_type_field, self.storage_type)
        if self.bucket_name_field:
            setattr(obj, self.bucket_name_field, self.bucket_name)
    else:
        if self.storage_type_field:
            setattr(obj, self.storage_type_field, '')
        if self.bucket_name_field:
            setattr(obj, self.bucket_name_field, '')

    return ret
```
