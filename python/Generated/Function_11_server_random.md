```python
def server_random(self):
    """Return the server's random value for the current SSL session.

    Returns:
        bytes: The server random value as a byte string, or None if no
            SSL session is available.
    """
    session = _lib.SSL_get_session(self._ssl)
    if session == _ffi.NULL:
        return None
    length = _lib.SSL_get_server_random(self._ssl, _ffi.NULL, 0)
    assert length > 0
    outp = _no_zero_allocator("unsigned char[]", length)
    _lib.SSL_get_server_random(self._ssl, outp, length)
    return _ffi.buffer(outp, length)[:]
```
