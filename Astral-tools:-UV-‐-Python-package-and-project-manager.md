# Ruff


# UV ‐ Python package and project manager

## Workspaces

UV workspaces let you split a large codebase into multiple packages that share one lockfile for consistent dependencies. Each package keeps its own pyproject.toml, but the workspace ensures cohesion across them. They’re designed for developing interconnected packages in a single repo while maintaining isolation and separation of concerns. However, they don’t fit well when packages need conflicting requirements or fully separate virtual environments.


### Example: Project Structure and pyproject toml
The project structure consists of root project with a series of accompanying libraries. The example below shows this structure and therefore has root at albatross, with two libraries (bird-feeder and seeds) in the packages directory

**pyproject.toml**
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

**Project structure**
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
* official Documentation: 
    * Ruff <https://docs.astral.sh/ruff/>
    * uv <https://docs.astral.sh/uv>
* Videos
    * ArjanCodes: The Best Way to Share Code and Dependencies in Python <https://www.youtube.com/watch?v=N_ypJwV8Q8I>
    * ArjanCodes: UV Just Got A Serious Upgrade <https://www.youtube.com/watch?v=CJJzrtHeLGI>
    * ArjanCodes: UV for Python… (Almost) All Batteries Included <https://www.youtube.com/watch?v=qh98qOND6MI>
    * CoreySchafer: Python Tutorial: UV <https://www.youtube.com/watch?v=AMdG7IjgSPM>
    * CoreySchafer: Python Tutorial: Ruff <https://www.youtube.com/watch?v=828S-DMQog8>
