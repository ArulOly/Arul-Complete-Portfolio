# Implement An Import-Export Utility — Community Health Education (Project 088571)

## Project overview

This project includes source code, sample data, and instructions to run it. It uses fictional records for the community health education scenario.

## Problem statement

The scenario needs a repeatable way to implement an import-export utility. This project practices API contracts using FastAPI GET /sample and POST /evaluate.

## Project objectives

- Validate records before processing.
- Demonstrate the project's workflow with 24 synthetic records.
- Report a known result and check malformed inputs.

## Technologies used

Guide platform: Python, FastAPI. This example uses FastAPI GET /sample and POST /evaluate.

## System architecture

`Input records → validation → domain processing → workflow → report`

## Features

Each record has a unique integer ID, an ISO date, a category, a numeric value, and notes. The sample generator fills these fields without using personal data.

## Prerequisites

Install FastAPI and its server with `python -m pip install 'fastapi[standard]'`.

## Complete source code

```python
"""Local portfolio project 088571."""


from datetime import date
from pathlib import Path
import csv
import io
import json
import sys


SCENARIO = 'Community Health Education'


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
    return rows, {}


def workflow(rows):
    buffer = io.StringIO()
    writer = csv.DictWriter(buffer, fieldnames=list(rows[0]))
    writer.writeheader()
    writer.writerows(rows)
    return {"csv": buffer.getvalue(), "exported": len(list(csv.DictReader(io.StringIO(buffer.getvalue()))))}


def run(records):
    rows, domain = adapt(validate(records))
    return {**workflow(rows), **domain}

from fastapi import Body, FastAPI, HTTPException

app = FastAPI()


@app.get("/sample")
def get_sample():
    return sample()


@app.post("/evaluate")
def evaluate_api(records: list[dict] = Body(...)):
    try:
        return run(records)
    except ValueError as exc:
        raise HTTPException(status_code=422, detail=str(exc)) from exc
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

Save the code as `project.py`. Run `uvicorn project:app --host 127.0.0.1`. Read `GET /sample` for the input array, then send that array to `POST /evaluate` using the local interactive docs at `http://127.0.0.1:8000/docs`.

## Example output

The sample report includes the field shown here.

```json
{
  "exported": 24
}
```

## Testing and validation

Ran the embedded project with its 24-record sample and checked the field below. Separate input checks rejected missing fields, duplicate IDs, out-of-range values, and empty lists. Boundary values 0 and 100 were accepted. The FastAPI test client also checked the sample route and an HTTP 422 response for empty input.

## Error handling

Invalid input results in a validation diagnostic. Use unique positive IDs, the shown fields, categories from the sample, and integer values from 0 to 100.

## Troubleshooting

Check the installed package, working directory, and JSON shape. Start with the built-in sample before changing input values.

## Limitations

The dataset is synthetic. This small exercise is suitable for local practice and does not establish production fitness or model generalization.

## Learning outcomes

Practice schema validation, API contracts, and repeatable verification.

## Conclusion

The sample produces a checkable result for implement an import-export utility in the community health education scenario.

[Back to the technology index](../README.md)
