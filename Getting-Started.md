
The simulation package uses `pyproject.toml` for packaging. You can install the software and all it's dependencies by using `pip`.

To install the latest version, run:

```
python3 -m pip install git+https://github.com/janpisl/Helsinki-public-transport-simulation/
```

Or, if you have the repository locally, set your working directory to the root of the repository and run:

```
python3 -m pip install path/to/local/repository
```

Since here `.` or the url is just the path to code repository. Either a local path, or a url to a git repo.

## Unit tests

To make sure your installation is configured and working correctly, you can run the `pytest` unit test suite:

```
python3 -m pytest tests/
```


## Running a simulation

The `tests/test_data/simulation_*` directories contain example data for running simulation scenarios.

In it's simplest form, simply supply the input data directory to the command line script:

```
python3 -m transit_simulation.cli ./tests/test_data/simulation_1
```


-------------------------


# Extra Docs (exclude form report)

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




## pyproject.toml

The file [`pyproject.toml`](
https://github.com/janpisl/Helsinki-public-transport-simulation/blob/master/pyproject.toml) is something a lot of python development tools use to read their configuration setting for that project. In the config file the `[tool.setting.name]` headers specify for which tool the specific setting are meant for.

The `[build-system]` config specifies that the packages can be build and installed using a fool called `flit`. The python package manager, `pip`, which is used to install python packages, reads the `[build-system]` config, figures out how to use `filt` and installs the package.

