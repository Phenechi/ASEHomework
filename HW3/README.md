# HW3: Fixing `meta.find_undeclared_variables` in Jinja 3.1.6

This folder contains [Jinja](https://github.com/pallets/jinja) 3.1.6 with a fix
for [pallets/jinja#2069](https://github.com/pallets/jinja/issues/2069), plus tests
that reproduce the bug and validate the fix.

> This README replaces Jinja's own `README.md` for the submission. The original
> is unchanged in the baseline commit `a4464f5`.

## The bug

`meta.find_undeclared_variables()` returns the variables a template looks up from
the render context. It wrongly reports a variable that is assigned in **every**
branch of an `if` statement:

```python
from jinja2 import Environment, meta

src = (
    "{% if control == 'something' %}{% set output = 1 %}"
    "{% elif control == 'something else' %}{% set output = 2 %}"
    "{% else %}{% set output = 3 %}{% endif %}{{ output }}"
)
meta.find_undeclared_variables(Environment().parse(src))
# expected: {'control'}
# Jinja 3.1.6: {'control', 'output'}
```

## Commits

The original Jinja 3.1.6 source is kept as its own commit, so every change made
for this assignment shows up as a diff on top of it.

| Commit | Description |
|---|---|
| `a4464f5` | Unmodified Jinja 3.1.6 (upstream commit `15206881c006c79667fe5154fe80c01c65410679`) |
| `78b9e6f` | Reproduction tests only. They **fail** on this commit. |
| `05ea312` | The fix, in `src/jinja2/idtracking.py`, plus a `CHANGES.rst` entry |
| `261f3d9` | Additional tests for related scenarios |
| `3512057` | This README |
| `8f9e908` | Refinement of the fix: a regression found during regression testing (see [below](#regression-found-during-validation)) |
| `7712e5e` | Tests for that regression |

To see every change made to Jinja (excluding this README), run this from inside `HW3/`:

```bash
git diff a4464f5 HEAD -- . ':(exclude)README.md'
```

## Setup

You need Python 3.8 or newer. This was tested with Python 3.12.7 on macOS.

```bash
git clone https://github.com/Phenechi/ASEHomework.git
cd ASEHomework/HW3
python3 -m venv .venv
.venv/bin/pip install -r requirements/tests.txt -e .
```

> **macOS note:** if the folder is inside an iCloud-synced location such as
> Desktop or Documents, iCloud may mark the venv's files as hidden. Python
> then skips the editable install and you get `ModuleNotFoundError: No module
> named 'jinja2'`. If that happens, create the venv outside the synced folder,
> for example `python3 -m venv ~/.venvs/hw3`, and use that path instead of `.venv`.

## Reproduce the original failure

Check out the commit that adds the reproduction tests but not the fix:

```bash
git checkout 78b9e6f
.venv/bin/pytest tests/test_api.py -k set_in_all_if_branches -v
```

All three cases fail:

```
FAILED tests/test_api.py::TestMeta::test_find_undeclared_variables_set_in_all_if_branches[if-elif-else]
FAILED tests/test_api.py::TestMeta::test_find_undeclared_variables_set_in_all_if_branches[if-else]
FAILED tests/test_api.py::TestMeta::test_find_undeclared_variables_set_in_all_if_branches[if-multiple-elif-else]
E       AssertionError: assert {'control', 'output'} == {'control'}
```

## Run the tests with the fix

```bash
git checkout main
.venv/bin/pytest tests/test_api.py -k set_in_all_if_branches -v      # reproduction tests: 3 passed
.venv/bin/pytest tests/test_api.py::TestMeta tests/test_core_tags.py::TestIfCondition tests/test_idtracking.py -v   # all related tests
.venv/bin/pytest                                                      # full suite: 955 passed
```

## Root cause

`meta.find_undeclared_variables()` reports every name that the compiler's symbol
tracking (`src/jinja2/idtracking.py`) marks as `resolve`, meaning "look it up in
the context". For an `if` statement, `FrameSymbolVisitor.visit_If` analyses each
branch separately, and `Symbols.branch_update` merges the results.

In 3.1.6, `branch_update` marked every name assigned in *any* branch as
`resolve`, without checking whether *every* path assigns it first. The compiler
then emitted a context lookup that can never be observed, and `meta` reported
it. This came from the fix for
[#1253](https://github.com/pallets/jinja/issues/1253) in 3.1.5, which removed an
older shortcut that was itself wrong:

- The shortcut only applied when the `if`, `elif` and `else` slots were all
  present, so plain `if`/`else` never qualified.
- Each `elif` was analysed as a nested `if` with no `else`, so it was already
  marked `resolve` before the merge.
- Merging the branches was last-write-wins, which hid a real read-before-assign
  and caused #1253's crash at render time.

## The fix

The fix is in [`src/jinja2/idtracking.py`](src/jinja2/idtracking.py) (+57 / −5 lines):

1. `visit_If` treats each `elif` as its own branch (its test plus its body),
   matching how the compiler generates `if`/`elif`. The `else` branch is always
   included and is empty when there is no `else`, representing the path where
   no branch runs.
2. `branch_update` loads a newly assigned name as `undefined` (no context
   lookup) only if **every** branch assigns it before reading it. All other
   names still resolve from the context, so a read before assignment (#1253)
   still works.
3. Reads inside **inner scopes** (`for`, `macro`, `call`, `filter`, `with`,
   `{% set %}…{% endset %}`) count as reads too. Symbol tracking does not visit
   inner scopes, so while analysing an `if` branch, `FrameSymbolVisitor`
   records the names they read before the branch assigns them, and those names
   keep resolving from the context.

### Regression found during validation

The first version of the fix (commit `05ea312`, steps 1 and 2 only) passed every
existing test. However, a probe of scenarios that no test covered found that it
changed rendering when an inner scope read the variable before a branch
assigned it:

```jinja
{% if c %}{% for i in [1] %}{{ out }}{% endfor %}{% set out = 'a' %}{% else %}{% set out = 'b' %}{% endif %}
```

Jinja 3.1.6 printed the context value of `out` inside the loop, but the first
version printed nothing (or raised `UndefinedError` with `StrictUndefined`).
Step 3 fixes this, and commit `7712e5e` adds tests for every kind of inner scope.

## Tests added

| File | Tests |
|---|---|
| `tests/test_api.py` (`TestMeta`) | **Reproduction:** if/elif/else, if/else, if with several elifs. **Additional (28):** assigned in only some branches; read before assignment (in a branch, an `elif` test, the `if` test, before the `if`, or inside an inner scope); nested conditionals; block `set`, tuple unpacking, `macro`, `import`; assignments inside `for`/`with` in a branch; `if` inside `for` loops and macros |
| `tests/test_core_tags.py` (`TestIfCondition`) | Rendering tests: the context value is used exactly on paths that don't assign the variable, including inner scopes (`for`, `macro`, `call`, `with`, `filter`, block `set`) and `include`/`import … with context` that run before the assignment |
| `tests/test_idtracking.py` | Symbol tracking results for the new `undefined` load and for read-before-assign |

## Results

| | Jinja 3.1.6 | With fix |
|---|---|---|
| Reproduction tests | 3 failed | 3 passed |
| Related test classes (`TestMeta`, `TestIfCondition`, `test_idtracking.py`; 61 tests, including the new ones) | 14 failed, 47 passed | 61 passed |
| Jinja's original 909 tests (unmodified test files) | 909 passed | 909 passed |
| Full test suite | 909 passed | 955 passed |

The 14 tests that fail on 3.1.6 are exactly the cases where a variable is
assigned on every path. The tests that expect a variable *to be reported*, and
all rendering tests, pass on both versions. So the fix does not simply hide
variables used in conditionals, and rendering is unchanged.

A randomized check (in the reflection report) generated 9,000 nested
if/elif/else templates with inner scopes and rendered each under every
combination of conditions. Output was identical to Jinja 3.1.6 in all of them,
and `find_undeclared_variables` never missed a variable that is actually read
from the context.

## Known limitation

A variable that is assigned in only *some* branches and then unconditionally
reassigned before it is read is still reported. For example, in
`{% if b %}{% set x = 2 %}{% endif %}{% set x = 3 %}{{ x }}`, `x` is reported
even though the context value is never used. This is not the
"every branch" case from the issue, and Jinja 3.1.4 and 3.1.6 behave the same
way. The result errs on the side of reporting too much, which is safe.
