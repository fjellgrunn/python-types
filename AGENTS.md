# Using fjell-types 0.1.0a1 with an agent

A local number can identify several records. Make the full address part of the type before a record crosses an interface.

**Read first.** Open [FJELL_AGENT.json](FJELL_AGENT.json) beside this file. Check `distribution` against the application before selecting `Key`, `Location`, `Item`, `loads`, `dumps`. This source preview uses pinned Git revisions. Check the exact commit before relying on an API or feature.

Construct the parent Key, then derive the entry with child. Inspect the serialized key and compare the typed values after decoding. Include a boolean as a failing numeric ID case because Python treats bool as a subclass of int.

**Skip it when appropriate.** An internal list of globally unique scalar identifiers has no owner to reconstruct.

**First test.** Feed the text "0" to a numeric contract. Reject it or keep it distinct under an explicitly mixed contract. A truthiness check that drops 0 fails.

Choose the [API references](agent/api.md), [integration guide](agent/use.md), [verification steps](agent/verify.md) or [task instructions](agent/SKILL.md). Use the source instructions only in a matching checkout. This guidance grants no access or permission to change a service.

---

## Working in the source repository

The following project notes apply to the source checkout. Some commands and links refer to tests or tools omitted from installed packages. Check the cited revision before comparing results.

# Fjell types for Python

Work in `src/fjell_types/__init__.py` and its tests. Keep changes within this component. Preserve typed IDs, nearest-first locations and strict envelope parsing. Keep database and HTTP dependencies out.

Read [the playbooks](docs/playbooks.md) and the public API in [README.md](README.md).
Use Python 3.11+. Keep direct Fjell dependencies pinned to reviewed commits. Do not
introduce a dependency on the integration package or reach into a sibling working tree.
Exercise failure paths with synthetic data in a disposable environment. Keep credentials
and real customer data out of code, fixtures, logs and test output.

Add a failing regression for the smallest relevant input, implement the fix and run
the commands below. Report revisions, enabled features, backend versions, skipped
checks and residual risks. Publishing and deployments are separate tasks.

```sh
ruff check src tests
ruff format --check src tests
mypy src
python -m pytest --cov=fjell_types --cov-branch
python -m build
```
