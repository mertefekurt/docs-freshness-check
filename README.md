# docs-freshness-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check docs-freshness-check`. This repository is archived.

Audit docs inventories for stale owners, old updates, and broken review cadence.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `unknown-owner` | high | Doc owner missing | Assign documentation owner |
| `stale-doc` | medium | Doc appears stale | Review and update doc |
| `no-review` | low | Review cadence missing | Add review cadence |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/docs-freshness-check.git
cd docs-freshness-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
doc api-auth owner unknown updated 2023 review none
```

```bash
docs-freshness-check examples/sample.txt
```

```text
# docs-freshness-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `unknown-owner` in `line:1`: doc owner missing
  - recommendation: assign documentation owner
- **medium** `stale-doc` in `line:1`: doc appears stale
  - recommendation: review and update doc
- **low** `no-review` in `line:1`: review cadence missing
  - recommendation: add review cadence
```

A record that passes every check looks like this:

```text
doc api-auth owner dx updated 2026 review quarterly
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/docs_freshness_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
