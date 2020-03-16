* `rm -rf docs/*`
* `rm -rf docsrc/m*.rst`
* `sphinx-apidoc -o docsrc ml_logger`
* `cd docsrc`
* `make html`
* `cd ..`
* `cp -r docsrc/_build/html/* docs/`