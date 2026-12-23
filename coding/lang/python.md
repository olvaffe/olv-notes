# Python

## Installation

- arch: `pacman -S python`
- debian: `apt install python3 python3-venv`

## venv

- python standard library includes `venv` and `ensurepip` modules
- `python -m venv <dir>` creates a new venv
  - `--without-pip` skips pip in the new venv
  - `--system-site-packages` allows the new venv to use system packages
- the convention is to use per-project venvs
  - `cd project`
  - `python -m venv .venv`
  - `source .venv/bin/activate`
  - `pip install -r requirements.txt`
  - `pip freeze > requirements.txt`
- per-user venv
  - `python -m venv --system-site-packages ~/.local/share/venv`
  - `export PATH="$HOME/.local/share/venv/bin:$PATH"`
  - to upgrade venv after system python upgrade,
    `/usr/bin/python -m venv --upgrade --system-site-packages ~/.local/share/venv`

## Packaging

- <https://packaging.python.org/en/latest/specifications/>
- a build backend turn a project into distributable packages
  - `pyproject.toml` is the standardized config for backends
    - `[build-system]` specifies the backend
      - `uv_build`, `hatchling`, etc. supports `.py`
      - `meson-python`, `setuptools` also supports native code
  - there are 3 types of artifacts
    - `.tar.gz` sdist for source package
    - `.whl` bdist for binary package
      - it can be installed to `site-packages/`
    - `.pth` edible bdist
      - it is also installed to `site-packages/`
      - but it is a pointer pointing to the project source
- a publisher publishes packages to indexes
  - standardized http api supports sdist/bdist uploads
    - `uv publish`, `hatch publish`, `poetry publish`, etc.
  - indexes such as pypi supports the http api
- an installer downloads and installs packages to `site-packages/`
  - `pip install`, `uv pip install`, etc.
- modern local dev flow
  - `uv sync` parses `pyproject.toml` and
    - inits `.venv`
    - installs deps from `pylock.toml`
    - installs the project as an edible bdist
  - it replaces
    - `python -m venv` and `source .venv/bin/activate`
    - `pip install -r requirements-dev.txt`
    - `pip install -e .`

## pip

- `pip list` lists installed packages
  - `pip list --outdated` lists outdated packages
- `pip install` installs specified packages
  - `pip install --upgrade pip`
  - meson requires `packaging` for version detection

## Tooling

- <https://github.com/astral-sh/uv>
- <https://github.com/astral-sh/ruff>

## Top GitHub Repos

- <https://github.com/ytdl-org/youtube-dl>, download youtube videos
- <https://github.com/yt-dlp/yt-dlp>, download youtube videos
- <https://github.com/django/django>, (server-side) web framework
- <https://github.com/fastapi/fastapi>, (server-side) web framework
- <https://github.com/pallets/flask>, (server-side) web framework
- <https://github.com/ansible/ansible>, IT automation
- <https://github.com/psf/requests>, http requests
- <https://github.com/psf/black>, python formatter
- <https://github.com/mitmproxy/mitmproxy>, http proxy for debugging
