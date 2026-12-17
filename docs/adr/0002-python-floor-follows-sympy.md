# Python floor follows SymPy's

essm is a thin layer over `sympy.physics.units`, so its supported Python versions are set by the oldest SymPy it supports: essm declares the same `requires-python` as that SymPy version. We require SymPy 1.14 or newer, so the floor is Python 3.9 and CI tests 3.9 through the latest stable release.

## Considered Options

- **Python's own support window** (3.11+ at the time of writing): rejected, because it would cut off users that SymPy itself still supports.
- **Keep supporting SymPy 1.6**: rejected, because its units API differs from current SymPy (for example `Dimension.is_dimensionless` was removed), which would mean two code paths.

## Consequences

- Python 3.9 and 3.10 stay supported even though they are past end of life, until SymPy drops them.
- When SymPy raises its floor, raising the SymPy minimum raises essm's Python floor with it.
