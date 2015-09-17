## Code changes

* Update `version` in setup.py
* Update `__version__` in azureml/http.py

## Build

```
python setup.py sdist
python setup.py bdist_wheel
```

## Publish to PyPI

```
python setup.py sdist upload
python setup.py bdist_wheel upload
```

