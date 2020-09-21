#### initial baby steps for contributors
- get contributor access from moderator (use gitter chat to get approval)
- must be working with python version `3.5+`
- uninstall `pytest-html-reporter` (if installed earlier)
- clone this github repository
- replace the last step in `pytest.ini` file with this (remove it before commit)
```
addopts = -vs -rf --html-report=./report
```
- install the library locally
```
pip install -e .
```
