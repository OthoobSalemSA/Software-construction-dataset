source : https://github.com/ojarva/python-sshpubkeys/blob/86dc1ab27ce82dcc091ce127416cc3ee219e9bec/sshpubkeys/keys.py#L251-L295

```python
def parse_options(self, options):
    """Parses ssh options string."""
    quote_open = False
    parsed_options = {}

    def parse_add_single_option(opt):
        """Parses and validates a single option, and adds it to parsed_options field."""
        if "=" in opt:
            opt_name, opt_value = opt.split("=", 1)
            opt_value = opt_value.replace('"', '')
        else:
            opt_name = opt
            opt_value = True
        if " " in opt_name or not self.OPTION_NAME_RE.match(opt_name):
            raise InvalidOptionNameError("%s is not valid option name." % opt_name)
        if self.strict_mode:
            for valid_opt_name, value_required in self.OPTIONS_SPEC:
                if opt_name.lower() == valid_opt_name:
                    if value_required and opt_value is True:
                        raise MissingMandatoryOptionValueError("%s is missing mandatory value." % opt_name)
                    break
            else:
                raise UnknownOptionNameError("%s is unrecognized option name." % opt_name)
        if opt_name not in parsed_options:
            parsed_options[opt_name] = []
        parsed_options[opt_name].append(opt_value)

    start_of_current_opt = 0
    i = 1  # Need to be set for empty options strings
    for i, character in enumerate(options):
        if character == '"':  # only double quotes are allowed, no need to care about single quotes
            quote_open = not quote_open
        if quote_open:
            continue
        if character == ",":
            opt = options[start_of_current_opt:i]
            parse_add_single_option(opt)
            start_of_current_opt = i + 1
            # Data begins after the first space
    if start_of_current_opt + 1 != i:
        opt = options[start_of_current_opt:]
        parse_add_single_option(opt)
    if quote_open:
        raise InvalidOptionsError("Unbalanced quotes.")
    return parsed_options
```

<details>
<summary>Source notice and license</summary>

[CodeSearchNet Python test record](https://huggingface.co/datasets/code-search-net/code_search_net/viewer/python/test?row=17003)

[License at the source revision](https://github.com/ojarva/python-sshpubkeys/blob/86dc1ab27ce82dcc091ce127416cc3ee219e9bec/LICENSE.txt)

```text
Copyright (c) 2014, Olli Jarva <olli@jarva.fi>
All rights reserved.

Redistribution and use in source and binary forms, with or without 
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, 
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its 
   contributors may be used to endorse or promote products derived from this
   software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR 
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

</details>
