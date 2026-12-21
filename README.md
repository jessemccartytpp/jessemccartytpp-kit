# jessemccartytpp-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m jessemccartytpp_kit.cli --help
```

```python
from jessemccartytpp_kit.core import JessemccartytppTool

tool = JessemccartytppTool()
print(tool)
```

## Layout

```
jessemccartytpp_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 jessemccartytpp
