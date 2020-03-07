* `rm -rf docs/*`
* `cd docsrc`
* `sphinx-apidoc -o . ../ml_logger`
* `make html`
* `cd ..`
* `cp -r docsrc/_build/html/* docs/`