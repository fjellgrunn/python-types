[![Fjell Types · Python. Primary and contained Items.](https://raw.githubusercontent.com/fjellgrunn/.github/852d51c72c2be6148576036a765d66b113c54f45/art/python-types.jpg)](https://getfjell.com/types.html?language=python)

[Field guide](https://getfjell.com/types.html?language=python) · [Diagram](https://getfjell.com/diagrams.html?language=python#flow-types) · [Connections](https://getfjell.com/architecture.html?language=python#part-types) · [Playbook](https://github.com/fjellgrunn/python-types/blob/deb16285d7f57ea5e4dc99bd98cae6e60ede4511/docs/playbooks.md) · [For agents](https://getfjell.com/agents.html)

# Fjell types for Python

> Choose this when a record needs its parent to be identified. Test entry `0` in two accounts and keep the two keys distinct.

**Source preview · Python 3.11+ · Apache-2.0**

Primary and contained keys, managed events and immutable JSON Item snapshots.

Build keys from the root toward the leaf. A primary key needs a kind and an ID.
A contained key carries one to five locations in nearest-parent-first order.
A reference points to a separate Item. The portable token includes the type of every ID.
Numeric zero is valid and differs from the string "0". Wire event times use UTC milliseconds.

The parser checks structural invariants at construction. Use the separate validation component
to check relationships across a batch. See the [wire profile](docs/contract.md) for details.

## Try this checkout

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest
```

```python
from fjell_types import Key

account = Key("account", "acct-7")
statement = account.child("statement", "2026-11")
entry = statement.child("entry", 0)
assert entry.parent() == statement
assert entry.token() == '["entry",0,["statement","2026-11"],["account","acct-7"]]'
```

## Component boundary

- Python distribution `fjell-types` exposes `fjell_types`. See the [implementation](src/fjell_types/__init__.py) and [contract tests](tests).
- Related Fjell dependencies in this language — No Fjell prerequisites.
- The [component guide](https://getfjell.com/types.html) compares roles across languages. The [Python integration repository](https://github.com/fjellgrunn/python) assembles the components.
- Use the checkout with Git available. Source dependencies, when present, use reviewed Git revisions. This preview has no package-registry release.

[Agent instructions](AGENTS.md) · [Playbooks](docs/playbooks.md) · [Implementation status](https://getfjell.com/languages.html#row-types)
