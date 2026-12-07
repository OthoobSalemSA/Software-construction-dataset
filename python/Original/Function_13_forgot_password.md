source : https://github.com/jazzband/django-ddp/blob/1e1954b06fe140346acea43582515991685e4e01/dddp/accounts/ddp.py#L536-L558

```python
def forgot_password(self, params):
    """Request password reset email."""
    username = self.get_username(params)
    try:
        user = self.user_model.objects.get(**{
            self.user_model.USERNAME_FIELD: username,
        })
    except self.user_model.DoesNotExist:
        self.auth_failed()

    minutes_valid = HASH_MINUTES_VALID[HashPurpose.PASSWORD_RESET]
    token = get_user_token(
        user=user, purpose=HashPurpose.PASSWORD_RESET,
        minutes_valid=minutes_valid,
    )

    forgot_password.send(
        sender=__name__,
        user=user,
        token=token,
        request=this.request,
        expiry_date=calc_expiry_time(minutes_valid),
    )
```

<details>
<summary>Source notice and license</summary>

[CodeSearchNet Python test record](https://huggingface.co/datasets/code-search-net/code_search_net/viewer/python/test?row=17077)

[License at the source revision](https://github.com/jazzband/django-ddp/blob/1e1954b06fe140346acea43582515991685e4e01/LICENSE)

```text
The MIT License (MIT)

Copyright (c) 2015 Tyson Clugg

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
```

</details>
