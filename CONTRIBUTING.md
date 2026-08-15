# Contributing

These rules come from watching real people ship their first product under time pressure. If you have run a build weekend, taught non-traditional builders, or shipped something yourself and found a rule that helped, we want it.

## What makes a good addition

- It came from something you actually observed, not something that sounds right
- It changes model behavior in a way you can describe
- It helps someone who cannot yet read the code they are shipping

## How

1. Fork and branch
2. Add or edit a rule in `.cursor/rules/`, keeping the numbered prefix convention
3. In your PR, tell us what happened that made you write it
4. Run `python3 scripts/build-legacy.py` if you have it, or note that the legacy file needs regenerating

## Style

Direct. Second person. Short lines. A rule the model can follow beats a principle it has to interpret.

Say what to do, not what to avoid, unless the thing to avoid is dangerous.
