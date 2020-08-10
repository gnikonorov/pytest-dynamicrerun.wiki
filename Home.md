### Releasing the package

Currently, [this guide](https://medium.com/@joel.barmettler/how-to-upload-your-python-package-to-pypi-65edc5fe9c56) is being used to publish this package.

#### Short version:
- `pip install twine`
- `python setup.py sdist`
- `twine upload dist/<THE_PACKAGE_THAT WAS JUST BUILT>`