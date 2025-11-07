# Workspaces
* organize large codebases by splitting them into multiple packages with common dependencies.
* each package defines its own pyproject.toml, but the workspace shares a single lockfile, ensuring that the workspace operates with a consistent set of dependencies.
* are intended to facilitate the development of multiple interconnected packages within a single repository. 
* enforce isolation and separation of concerns
* are not suited for cases in which members have conflicting requirements, or desire a separate virtual environment for each member

## Example: Project Structure and pyproject toml
* root project with a series of accompanying libraries
* the example has a root at albatross, with two libraries (bird-feeder and seeds) in the packages directory

pyproject.toml
```
[project]
name = "albatross"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["bird-feeder", "tqdm>=4,<5"]

[tool.uv.sources]
bird-feeder = { workspace = true }

[tool.uv.workspace]
members = ["packages/*"]
exclude = ["packages/seeds"]
```

Project structure
```
albatross
├── packages
│   ├── bird-feeder
│   │   ├── pyproject.toml
│   │   └── src
│   │       └── bird_feeder
│   │           ├── __init__.py
│   │           └── foo.py
│   └── seeds
│       ├── pyproject.toml
│       └── src
│           └── seeds
│               ├── __init__.py
│               └── bar.py
├── pyproject.toml
├── README.md
├── uv.lock
└── src
	└── albatross
		└── main.py
```


# Links and Ressources
* official Documentation: <https://docs.astral.sh/uv>
* Videos
    * ArjanCodes: The Best Way to Share Code and Dependencies in Python <https://www.youtube.com/watch?v=N_ypJwV8Q8I>
    * ArjanCodes: UV Just Got A Serious Upgrade <https://www.youtube.com/watch?v=CJJzrtHeLGI>
    * ArjanCodes: UV for Python… (Almost) All Batteries Included <https://www.youtube.com/watch?v=qh98qOND6MI>