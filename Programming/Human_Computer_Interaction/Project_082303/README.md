# Create An Anomaly Report — Public Transport Timetable (Project 082303)

## Project overview

This project includes source code, sample data, and instructions to run it. It uses fictional records for the public transport timetable scenario.

## Problem statement

The scenario needs a repeatable way to create an anomaly report. This project practices usability testing using synthetic usability tasks and a semantic HTML viewer.

## Project objectives

- Validate records before processing.
- Demonstrate the project's workflow with 24 synthetic records.
- Report a known result and check malformed inputs.

## Technologies used

Guide platform: HTML, JavaScript. This example uses synthetic usability tasks and a semantic HTML viewer. The validation below describes the tools actually run.

## System architecture

`Input records → validation → domain processing → workflow → report`

## Features

Each record has a unique integer ID, an ISO date, a category, a numeric value, and notes. The sample generator fills these fields without using personal data.

## Prerequisites

Use Python 3.10 or later.

## Complete source code

```python
"""Local portfolio project 082303."""


from datetime import date
from pathlib import Path
import json
import statistics
import sys


SCENARIO = 'Public Transport Timetable'


def sample():
    names = ("current", "review", "archive")
    return [
        {"id": i, "timestamp": date(2026, 1, i).isoformat(),
         "category": names[(i - 1) % 3], "value": (20, 50, 80)[(i - 1) % 3],
         "notes": "Alpha sample" if i == 1 else f"{SCENARIO} record {i}"}
        for i in range(1, 25)
    ]


def validate(rows):
    if not isinstance(rows, list) or len(rows) < 2:
        raise ValueError("Provide at least two records")
    seen = set()
    for row in rows:
        if not isinstance(row, dict) or set(row) != {"id", "timestamp", "category", "value", "notes"}:
            raise ValueError("Missing or unexpected fields")
        key = row["id"]
        if type(key) is not int or key < 1 or key in seen:
            raise ValueError("IDs must be unique positive integers")
        seen.add(key)
        date.fromisoformat(row["timestamp"]) if isinstance(row["timestamp"], str) else fail_timestamp()
        if row["category"] not in ("current", "review", "archive"):
            raise ValueError("Unexpected category")
        if type(row["value"]) is not int or not 0 <= row["value"] <= 100:
            raise ValueError("Value must be an integer from 0 to 100")
        if not isinstance(row["notes"], str) or not row["notes"].strip():
            raise ValueError("Notes cannot be blank")
    return rows


def fail_timestamp():
    raise ValueError("Timestamp must use an ISO date")


def adapt(rows):
    task_labels = [("browse", item["id"]) for item in rows if item["category"] == "current"]
    return rows, {"sample_tasks": len(task_labels), "first_task": list(task_labels[0]) if task_labels else []}


def workflow(rows):
    return {"review": [r["id"] for r in rows if abs(r["value"] - statistics.median(x["value"] for x in rows)) > 25]}


def run(records):
    rows, domain = adapt(validate(records))
    return {**workflow(rows), **domain}

if __name__ == "__main__":
    try:
        records = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8")) if len(sys.argv) == 2 else sample()
        if len(sys.argv) > 2:
            raise ValueError("Use python project.py [sample.json]")
        print(json.dumps(run(records), indent=2, ensure_ascii=False))
    except (ValueError, OSError, RecursionError) as exc:
        print(f"Input error: {exc}", file=sys.stderr)
        raise SystemExit(2) from exc
```

## Implementation explanation

`sample()` creates fictional input. `validate()` checks the data contract. `adapt()` demonstrates the domain tool or model, and `workflow()` produces the result for this guide.

## Sample input data

The first record is shown below. The source generates the full 24-record fixture.

```json
{
  "id": 1,
  "timestamp": "2026-01-01",
  "category": "current",
  "value": 20,
  "notes": "Alpha sample"
}
```

## Execution instructions

Save the code as `project.py`. Run `python project.py` for the embedded sample, or pass a JSON input file as the only argument.

Save this optional viewer as `report.html` and open it in a browser. It displays the sample result and uses a native disclosure that supports keyboard activation.

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Public Transport Timetable report</title>
<main>
  <h1>Public Transport Timetable report</h1>
  <details>
    <summary>Show sample results</summary>
    <pre>{
  &quot;review&quot;: [
    1,
    3,
    4,
    6,
    7,
    9,
    10,
    12,
    13,
    15,
    16,
    18,
    19,
    21,
    22,
    24
  ],
  &quot;sample_tasks&quot;: 8,
  &quot;first_task&quot;: [
    &quot;browse&quot;,
    1
  ]
}</pre>
  </details>
</main>
</html>
```

## Example output

The sample report includes the field shown here.

```json
{
  "review": [
    1,
    3,
    4,
    6,
    7,
    9,
    10,
    12,
    13,
    15,
    16,
    18,
    19,
    21,
    22,
    24
  ],
  "sample_tasks": 8,
  "first_task": [
    "browse",
    1
  ]
}
```

## Testing and validation

Ran the embedded project with its 24-record sample and checked the field below. Separate input checks rejected missing fields, duplicate IDs, out-of-range values, and empty lists. Boundary values 0 and 100 were accepted. The optional HTML was parsed and checked for its disclosure markup. Browser and assistive technology behavior remain unverified.

## Error handling

Invalid input results in a validation diagnostic. Use unique positive IDs, the shown fields, categories from the sample, and integer values from 0 to 100.

## Troubleshooting

Check the installed package, working directory, and JSON shape. Start with the built-in sample before changing input values.

## Limitations

The dataset is synthetic. This small exercise is suitable for local practice and does not establish production fitness or model generalization.

## Learning outcomes

Practice schema validation, usability testing, and repeatable verification.

## Conclusion

The sample produces a checkable result for create an anomaly report in the public transport timetable scenario.

[Back to the technology index](../README.md)
