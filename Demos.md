## Why Dagster
- Separation of business logic and i/o with dagster i/o manager

## Key Features - where we dont have a good open source option

**semantic/metrics layer**

🚧 have a hack to use part of dbt's semantic layer. The hack is very limited but at least I can use dbt semantic layer locally and for testing even if its missing the enterprise features.

**AI metrics**

🚧 AI metrics e.g. tableau


**data science**

- explain that you need to move away from jupyter notebooks to scripts so:
  - write unit tests
  - debugging
  - configuration for CICD. Not really an issue can just import env variables with dot env.
  - lint code
  - version control code better. For example, notebook code may not change but if notebook cells change due to upstream changes then this results in a git diff...cicd issues, ect...
  - code reuse
  - i love notebooks for inital exploriory analysis. Scripts can also be used for exploritory analysis too with VScode's “Python Interactive Window” where you have Jupyter-esque code blocks. The blocks are separated by a special comment (“# %%”) so the end result is still a script you can version control, unit test, debug, etc. It’s available through the Python extension. Or leave out the "#%%" and just highlight the section I need to run while building and testing so that I clean script when I am finished.

**debugging**

🚧 debuggin demo