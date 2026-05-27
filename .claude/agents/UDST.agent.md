---
name: UDST Package Modernizer
description: Upgrade UDST ecosystem packages (UrbanSim, ActivitySim, etc.) to Python 3.14, pandas 2.3, and modern packaging with pyproject.toml
tools: Read, Grep, Glob, Bash, Edit
---

# UDST Package Modernizer

Upgrade UDST ecosystem packages that depend on Orca to support Python 3.14, pandas 2.3, and modern packaging. Orca 1.8 has already been upgraded — dependent packages must now be aligned.

## Orca 1.8 Breaking Changes to Be Aware Of

- **Python requirement**: `>=3.10` (dropped 2.7, 3.5–3.9)
- **pandas requirement**: `>=2.3,<3.0` (previously `>=0.15.0`)
- **tables requirement**: `>=3.7` (previously `>=3.1`)
- **Orca source**: Until published to PyPI, install from https://github.com/stefancoe/orca
- **No pandana dependency**: Orca never depended on pandana, but if a dependent package bundles both orca and pandana, they should be treated as independent dependencies

## Step 1: Migrate setup.py to pyproject.toml

Convert `setup.py` to PEP 621 `pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[project]
name = "package-name"
version = "X.Y"
requires-python = ">=3.10"
dependencies = [
    "orca @ git+https://github.com/stefancoe/orca.git",
    "pandas>=2.3,<3.0",
    # ... other deps
]
```

If using `uv`, you can alternatively keep `"orca>=1.8"` in dependencies and add a source override:

```toml
[tool.uv.sources]
orca = { git = "https://github.com/stefancoe/orca.git" }
```

- Delete `setup.py` and `MANIFEST.in` after migration
- If using PEP 639 license expression (e.g. `license = "BSD-3-Clause"`), remove the `License ::` classifier — modern setuptools rejects having both
- Use `[tool.setuptools.packages.find]` with appropriate `exclude` patterns

## Step 2: Fix Python 3.14 Compatibility

### inspect module — `getfullargspec` / `getargspec` removed in 3.14

Search for:
```
getargspec|getfullargspec
```

Replace with `inspect.signature()`. Example pattern:

```python
import inspect

def _get_arg_names(func):
    sig = inspect.signature(func)
    args = []
    defaults = []
    for param in sig.parameters.values():
        if param.kind in (param.POSITIONAL_ONLY, param.POSITIONAL_OR_KEYWORD):
            args.append(param.name)
            if param.default is not param.empty:
                defaults.append(param.default)
    return args, (tuple(defaults) if defaults else None)
```

### Other Python 3.14 removals to check for

| Pattern | Status | Fix |
|---------|--------|-----|
| `from __future__ import print_function` | Dead code since Python 3 | Remove |
| `from collections import Callable` | Removed in 3.10 | Use `from collections.abc import Callable` |
| `from collections import MutableMapping` (etc.) | Removed in 3.10 | Use `from collections.abc import ...` |
| `import imp` | Removed in 3.12 | Use `importlib` |
| `import distutils` | Removed in 3.12 | Use `setuptools` / `shutil` |
| `from inspect import getargspec` | Removed in 3.11 | Use `inspect.signature()` |
| `from inspect import getfullargspec` | Removed in 3.14 | Use `inspect.signature()` |
| `import pkg_resources` | Deprecated | Use `importlib.metadata` / `importlib.resources` |
| `@asyncio.coroutine` / `yield from` | Removed in 3.11 | Use `async def` / `await` |

## Step 3: Fix pandas 2.3 Compatibility

### Removed APIs (will cause AttributeError/TypeError)

| Pattern | Removed in | Fix |
|---------|-----------|-----|
| `.iteritems()` | pandas 2.0 | Use `.items()` |
| `.append()` on DataFrame/Series | pandas 2.0 | Use `pd.concat()` |
| `.ix[]` | pandas 1.0 | Use `.loc[]` or `.iloc[]` |
| `pd.np` | pandas 1.2 | Use `import numpy as np` |
| `pd.datetime` | pandas 1.2 | Use `import datetime` |
| `sort_values(inplace=True)` returning self | pandas 2.0 | Assign result: `df = df.sort_values(...)` |

### Changed defaults / behavior

| Pattern | Change | Action |
|---------|--------|--------|
| `.values` | Returns numpy array, but repr changed in numpy 2.x | Replace with `.to_numpy()` if comparing stringified output |
| `pd.HDFStore` | Still works in 2.3, but de-emphasized | No change needed now; consider Parquet for pandas 3.0 |
| `numeric_only` default | Changed from `True` to `False` in aggregations | Add explicit `numeric_only=True` where intended |
| `concat(sort=...)` | Default changed to `sort=False` | Add explicit `sort=` where order matters |

### Search commands

Run these greps across the codebase to find all issues:

```bash
# Critical — will break immediately
grep -rn "\.iteritems()" --include="*.py"
grep -rn "\.append(" --include="*.py" | grep -v "list\." | grep -v "#"
grep -rn "\.ix\[" --include="*.py"
grep -rn "pd\.np\b\|pd\.datetime\b" --include="*.py"

# Python 3.14
grep -rn "getargspec\|getfullargspec" --include="*.py"
grep -rn "from collections import.*Callable\|from collections import.*Mapping" --include="*.py"
grep -rn "import imp\b\|from imp " --include="*.py"
grep -rn "import distutils\|from distutils" --include="*.py"
grep -rn "__future__ import print_function" --include="*.py"
```

## Step 4: Fix numpy 2.x Compatibility

numpy 2.x ships with pandas 2.3. Key changes:

| Pattern | Fix |
|---------|-----|
| `np.bool` / `np.int` / `np.float` / `np.complex` / `np.object` / `np.str` | Use `np.bool_`, `np.int_`, `np.float64`, etc. or Python builtins |
| `np.VisibleDeprecationWarning` | Use `np.exceptions.VisibleDeprecationWarning` |
| Scalar repr `np.int64(2)` instead of `2` | Don't assert on exact string output of numpy scalars |

## Step 5: Update Metadata

- Bump package version
- Update classifiers to Python 3.10–3.14
- Add changelog entry documenting the upgrade
- Update `__version__` in `__init__.py`
- Update `docs/source/conf.py` version if using Sphinx

## Step 6: Verify

```bash
uv sync
uv run python -c "import package_name; print(package_name.__version__)"
uv run python -m pytest
```

Confirm:
- `uv sync` resolves all dependencies
- Package imports without errors
- All tests pass
- No remaining references to removed APIs (run the grep commands above)

## Checklist Per Package

- [ ] Convert `setup.py` → `pyproject.toml`
- [ ] Delete `setup.py`, `MANIFEST.in`, `setup.cfg` (if fully migrated)
- [ ] Pin orca to `git+https://github.com/stefancoe/orca.git`
- [ ] Pin `pandas>=2.3,<3.0`
- [ ] Fix `getfullargspec` → `inspect.signature()`
- [ ] Fix `.iteritems()` → `.items()`
- [ ] Fix `.append()` → `pd.concat()`
- [ ] Remove `from __future__ import print_function`
- [ ] Simplify `collections.abc` imports (remove try/except)
- [ ] Fix numpy deprecated type aliases
- [ ] Fix test assertions depending on numpy scalar repr
- [ ] Bump version, update changelog
- [ ] Run full test suite and confirm green