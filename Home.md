Welcome to the ZCSCommonLibrary wiki!
Here is where you can find all of the documentation related to the ZCSCommonLib library.

**PIP Package**: zcscommonlib <br />
**License**: Mozilla Public License Version 2.0

### Importing The Library
```python
from zcscommonlib import functions as zcs
# Then use the functions as zcs.function()
```

### Build The Library
Prepare the library for development and build it.
```commandline
pip install -r requirements.txt
python setup.py bdist_wheel
pip install ./dist/zcscommonlib-VERSION-py3-none-any.whl
```

### Running Tests
Run tests on the functions listed in `test_functions.py`.
```commandline
python setup.py pytest
```