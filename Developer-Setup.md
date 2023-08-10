Many different setups are possible. There is no _right_ way of setting up your environment. The following serves as self-documentation and example.

## [rgaudin](https://github.com/rgaudin)'s with Sublime Text

- macOS
- Python for each minor stable using [python.org packages](https://www.python.org/downloads/)
- [hatch](https://pypi.org/project/hatch/) installed globally
- [Sublime Text 4](https://www.sublimetext.com/) (proprietary)
  - [LSP](https://lsp.sublimetext.io/)
  - [LSP-ruff](https://packagecontrol.io/packages/LSP-ruff)
  - [LSP-pyright](https://github.com/sublimelsp/LSP-pyright)
  - [Debugger](https://github.com/daveleroy/SublimeDebugger)
  - [sublack](https://github.com/jgirardet/sublack)
  - [TOML](https://github.com/jasonwilliams/sublime_toml_highlighting)
  - [Trailing Spaces](https://github.com/SublimeText/TrailingSpaces)
  - _non-required but useful for openZIM projects_
  - [Vue Syntax Highlighting](https://github.com/vuejs/vue-syntax-highlight)
  - [Pretty YAML](https://github.com/aukaost/SublimePrettyYAML)
  - [LSP-json](https://github.com/sublimelsp/LSP-json)
  - [LSP-dockerfile](https://github.com/sublimelsp/LSP-dockerfile)
  - [JSON Reindent](https://github.com/ThomasKliszowski/json_reindent)
  - [Dockerfile Syntax Highlighting](https://github.com/asbjornenge/Docker.tmbundle)

```sh
# create (if missing) default env, installing dependencies
# also verifies default env's python version (use a matrix for default with a single value to set otherwise)
hatch run python -V

# make sure it's correct
hatch env show
hatch env find

# symlink hatch's default environment into `./.venv` (in project)
ln -s "$(hatch env find)" .venv
```

The key part is the symlink to `.venv` so that LSP-pyright and other tool can automatically find the environment and properly detect the installed dependencies.