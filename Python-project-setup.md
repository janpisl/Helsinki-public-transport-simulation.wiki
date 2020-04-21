

There is a cool tool called [cookiecutter](https://github.com/cookiecutter/cookiecutter) that is super convenient to set up new projects from scratch. This project was set up using a cookie cutter template, and the making some manual changes.


# Extra Tools included

## pyproject.toml

The file [`pyproject.toml`](
https://github.com/janpisl/Helsinki-public-transport-simulation/blob/master/pyproject.toml) is something a lot of python development tools use to read their configuration setting for that project. In the config file the `[tool.setting.name]` headers specify for which tool the specific setting are meant for.

The `[build-system]` config specifies that the packages can be build and installed using a fool called `flit`. The python package manager, `pip`, which is used to install python packages, reads the `[build-system]` config, figures out how to use `filt` and installs the package.

With this `pyproject.toml` setup, you can the package, and all the dependencies by using `pip` similar to most normal packages.

For example, this should work:

```
python3 -m pip install https://github.com/janpisl/Helsinki-public-transport-simulation/
```

Or, if you have the repository cloned, and your working directory is the root of the repository

```
python3 -m pip install .
```

Since here `.` or the url is just the path to code repository. Either a local path, or a url to a git repo.

## Unit tests

The `tests`](
https://github.com/janpisl/Helsinki-public-transport-simulation/blob/master/tests/) directory has setup files for running unit tests on the actual code using `pytest`. The [pytest docs](https://docs.pytest.org/en/latest/) explain the basic concept pretty well. Once you get used to unit test, it's a really nice way to work.

## cli.py and entry points

[`cli.py`](https://github.com/janpisl/Helsinki-public-transport-simulation/blob/master/transit_simulation/cli.py) and the `[tool.flit.scripts]` configuration together make on a script entry point. 

The config:

```
[tool.flit.scripts]
transit_simulation = "transit_simulation.cli:main"
```
Means, if you install the package using `python -m pip install <path>` it will also create on a new command called `transit_simulation` available on your normal command line. 

It could be a tool that is used something like this:

```
transit_timulation --roads=./data/roads.json --outputs_directory=./results
``` 

This way it's convenient to build command line tools based on our own libraries.

The `transit_simulation.cli:main` part in the config means it runs the `main` function of the file in `/transit_simulation/cli.py`

