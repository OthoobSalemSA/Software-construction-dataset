source : https://github.com/SmokinCaterpillar/pypet/blob/97ad3e80d46dbdea02deeb98ea41f05a19565826/pypet/pypetlogging.py#L498-L548

```python
def check_log_config(self):
    """ Checks and converts all settings if necessary passed to the Manager.

    Searches for multiprocessing options as well.

    """
    if self.report_progress:
        if self.report_progress is True:
            self.report_progress = (5, 'pypet', logging.INFO)
        elif isinstance(self.report_progress, (int, float)):
            self.report_progress = (self.report_progress, 'pypet', logging.INFO)
        elif isinstance(self.report_progress, str):
            self.report_progress = (5, self.report_progress, logging.INFO)
        elif len(self.report_progress) == 2:
            self.report_progress = (self.report_progress[0], self.report_progress[1],
                                    logging.INFO)

    if self.log_config:
        if self.log_config == pypetconstants.DEFAULT_LOGGING:
            pypet_path = os.path.abspath(os.path.dirname(__file__))
            init_path = os.path.join(pypet_path, 'logging')
            self.log_config = os.path.join(init_path, 'default.ini')

        if isinstance(self.log_config, str):
            if not os.path.isfile(self.log_config):
                raise ValueError('Could not find the logger init file '
                                 '`%s`.' % self.log_config)
            parser = NoInterpolationParser()
            parser.read(self.log_config)
        elif isinstance(self.log_config, cp.RawConfigParser):
            parser = self.log_config
        else:
            parser = None

        if parser is not None:
            self._sp_config = self._parser_to_string_io(parser)
            self._mp_config = self._find_multiproc_options(parser)
            if self._mp_config is not None:
                self._mp_config = self._parser_to_string_io(self._mp_config)

        elif isinstance(self.log_config, dict):
            self._sp_config = self.log_config
            self._mp_config = self._find_multiproc_dict(self._sp_config)

    if self.log_stdout:
        if self.log_stdout is True:
            self.log_stdout = ('STDOUT', logging.INFO)
        if isinstance(self.log_stdout, str):
            self.log_stdout = (self.log_stdout, logging.INFO)
        if isinstance(self.log_stdout, int):
            self.log_stdout = ('STDOUT', self.log_stdout)
```

<details>
<summary>Source notice and license</summary>

The upstream module credits Robert Meyer.

[CodeSearchNet Python test record](https://huggingface.co/datasets/code-search-net/code_search_net/viewer/python/test?row=12420)

[License at the source revision](https://github.com/SmokinCaterpillar/pypet/blob/97ad3e80d46dbdea02deeb98ea41f05a19565826/LICENSE)

```text
Copyright (c) 2013-2018, Robert Meyer
All rights reserved.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

  Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

  Redistributions in binary form must reproduce the above copyright notice, this
  list of conditions and the following disclaimer in the documentation and/or
  other materials provided with the distribution.

  Neither the name of the author nor the names of other contributors
  may be used to endorse or promote products
  derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

</details>
