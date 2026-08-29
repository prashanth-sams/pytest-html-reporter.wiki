###

```bash
pip install --upgrade build twine
rm -rf build/ dist/ *.egg-info
```

### Build Package

```
python setup.py sdist
```

### Publish Package

> ##### Test package before publish
```
twine upload -r testpypi dist/*
```

> ##### Push package to pypi
```
twine upload dist/*
```