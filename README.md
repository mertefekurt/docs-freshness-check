# Docs Freshness Check

![Docs Freshness Check cover](assets/readme-cover.svg)

Audit docs inventories for stale owners, old updates, and broken review cadence.

`Python`

## Start here

```bash
git clone https://github.com/mertefekurt/docs-freshness-check.git
cd docs-freshness-check
python -m pip install -e ".[dev]"
docs-freshness-check examples/sample.txt
```

## Project map

```text
risky: doc api-auth owner unknown updated 2023 review none
clean: doc api-auth owner dx updated 2026 review quarterly
```

## Repository

[Open the source on GitHub →](https://github.com/mertefekurt/docs-freshness-check)

[MIT License](LICENSE)
