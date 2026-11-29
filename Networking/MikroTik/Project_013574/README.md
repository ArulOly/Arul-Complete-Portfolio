# MikroTik: Performance Baseline — Reporting for Branch Office Simulator (Project 013574)

## Project overview

A simulated branch office provides the setting for this performance baseline exercise. This project includes source code, sample data, and instructions to run it. The readings are synthetic.

## Problem statement

The branch office simulator setting needs a repeatable check for performance baseline using a documented sample.

## Project objectives

- Check p95 latency in milliseconds with a local sample and a documented threshold.
- Return the detailed readings and flag count for review.
- Reproduce the sample result and inspect how the project handles its documented edge case.

## Technologies used

MikroTik practice commands and a portable shell check for synthetic observations.

## System architecture

`Synthetic readings → validation → threshold evaluation → report`

## Features

- Check p95 latency in milliseconds with a local sample and a documented threshold.
- Return the detailed readings and flag count for review.

## Prerequisites

Use Bash for the fixture and an isolated MikroTik practice environment for the platform example. Use a text editor and a local practice directory.

## Complete MikroTik source code

```bash
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C

mode=report
threshold=80
operator=gt
primary=(96 80)
fallback=()
if (( $# )); then
  primary=("$@")
fi
source=primary
active=("${primary[@]}")
if (( ${#active[@]} == 0 )) && [[ $mode == recovery ]]; then
  active=("${fallback[@]}")
  source=fallback
fi
(( ${#active[@]} )) || { printf '%s\n' 'Provide at least one reading.' >&2; exit 2; }
flagged=0
for reading in "${active[@]}"; do
  if [[ ! $reading =~ ^[0-9]{1,9}$ ]]; then
    printf '%s\n' 'Expected a nonnegative integer with at most nine digits.' >&2
    exit 2
  fi
  number=$((10#$reading))
  case $operator in
    lt) if (( number < threshold )); then ((flagged+=1)); fi ;;
    gt) if (( number > threshold )); then ((flagged+=1)); fi ;;
    ge) if (( number >= threshold )); then ((flagged+=1)); fi ;;
  esac
done
printf '{"source":"%s","readings":%d,"flagged":%d}\n' "$source" "${#active[@]}" "$flagged"
```

## Implementation explanation

The cutoff is 80 with comparison gt. A flagged observation means latency above baseline.

## Sample input data

The program embeds this synthetic input.

```json
{
  "project": "013574",
  "asset": "BRANCH-08",
  "metric": "p95 latency in milliseconds",
  "limit": 80,
  "comparison": "gt",
  "finding": "latency above baseline",
  "mode": "report",
  "primary": [
    96,
    80
  ],
  "fallback": []
}
```

## Execution instructions

Save the main code block as `practice.sh` and run `bash practice.sh`. Pass integer arguments to try different readings.

### Platform practice

In an isolated RouterOS practice session, paste the block into the terminal to calculate the sample's flagged count. It only uses local variables and prints a result.

```text
{
  :local flagged 0
  :if (96 > 80) do={ :set flagged (\$flagged + 1) }
  :if (80 > 80) do={ :set flagged (\$flagged + 1) }
  :put ("project=013574 flagged=" . \$flagged)
}
```

## Example output

Illustrative excerpt for the synthetic sample.

```json
{
  "source": "primary",
  "readings": 2,
  "flagged": 1
}
```

## Testing and validation

Executed the Bash fixture check, confirmed the sample report, and observed exit status 2 with malformed input. The separate MikroTik example has not been executed on the target platform.

```json
{
  "source": "primary",
  "readings": 2,
  "flagged": 1
}
```

## Error handling

Malformed or negative readings produce a diagnostic. Recovery uses its fallback when the primary list is empty.

## Troubleshooting

- Confirm the documented runtime and copy the complete source block.
- Start with the documented sample and use the filename or request path shown above.
- Compare the observed value with the example before changing an input.

## Limitations

The main report uses synthetic observations. The separate platform example is for an isolated practice environment.

## Learning outcomes

Practice performance baseline using MikroTik and check a repeatable reporting workflow in the branch office simulator scenario.

## Conclusion

The project records an observable performance baseline result for training case `BRANCH-08`.

[Back to the MikroTik project index](../README.md)
