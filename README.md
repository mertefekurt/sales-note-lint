# sales-note-lint

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check sales-note-lint`. This repository is archived.

Check sales call notes for missing next step, decision maker, and timeline.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `unknown-decision-maker` | high | Decision maker missing | Identify buyer or sponsor |
| `missing-next-step` | medium | Next step missing | Record concrete follow-up |
| `missing-timeline` | low | Timeline missing | Capture buying timeline |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/sales-note-lint.git
cd sales-note-lint
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
decision_maker unknown next_step none timeline missing
```

```bash
sales-note-lint examples/sample.txt
```

```text
# sales-note-lint report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `unknown-decision-maker` in `line:1`: decision maker missing
  - recommendation: identify buyer or sponsor
- **medium** `missing-next-step` in `line:1`: next step missing
  - recommendation: record concrete follow-up
- **low** `missing-timeline` in `line:1`: timeline missing
  - recommendation: capture buying timeline
```

A record that passes every check looks like this:

```text
decision_maker CTO next_step send proposal timeline 2w
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/sales_note_lint/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
