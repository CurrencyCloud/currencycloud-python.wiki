This is intended for the SDK developers.


### Prerequisites

Create a .pypirc file in your home directory with this contents:

```yaml
[distutils]
index-servers =
    pypi
    test

[pypi]
username:USER_NAME
password:PASSWORD

[test]
repository:https://testpypi.python.org/pypi
username:USER_NAME
password:PASSWORD
```

$ pip install twine

### To do a release:
0. Get the latest code.

     ```sh
    cd currencycloud-python
    checkout master
    git pull
    ```
0. $ python setup.py sdist
0. $ python setup.py register -r pypi
0. $ twine upload -r pypi dist/currencycloud-0.7.0.tar.gz

### To do a release (test):
0. Get the latest code.

     ```sh
    cd currencycloud-python
    checkout master
    git pull
    ```
0. $ python setup.py sdist
0. $ python setup.py register -r test
0. $ twine upload -r test dist/currencycloud-0.7.0.tar.gz

