# Windows Server 2025: Performance Baseline — Usability Improvement for Branch Office Simulator (Project 001575)

## Project overview

A simulated branch office provides the setting for this performance baseline exercise. This project includes source code, sample data, and instructions to run it. The readings are synthetic.

## Problem statement

The branch office simulator setting needs a repeatable check for performance baseline using a documented sample.

## Project objectives

- Check p95 latency in milliseconds with a local sample and a documented threshold.
- Use a concise result that labels the metric and its flagged count.
- Reproduce the sample result and inspect how the project handles its documented edge case.

## Technologies used

PowerShell 7, local collections, and JSON.

## System architecture

`Synthetic readings → validation → threshold evaluation → report`

## Features

- Check p95 latency in milliseconds with a local sample and a documented threshold.
- Use a concise result that labels the metric and its flagged count.

## Prerequisites

Use PowerShell 7.5 or a compatible PowerShell 7 release. Use a text editor and a local practice directory.

## Complete Windows Server 2025 source code

```powershell
param([string[]]$Reading)
Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$mode = 'summary'
$rule = 'gt'
$threshold = 80
$primary = @(96)
$fallback = @()
if ($PSBoundParameters.ContainsKey('Reading')) { $primary = @($Reading) }
$source = 'primary'
$active = $primary
if ($active.Count -eq 0 -and $mode -eq 'recovery') {
    $source = 'fallback'
    $active = $fallback
}
if ($active.Count -eq 0) { throw 'Provide a reading.' }

$flagged = 0
foreach ($item in $active) {
    if ([string]$item -cnotmatch '^[0-9]{1,9}$') {
        throw 'Expected a nonnegative integer with at most nine digits.'
    }
    $number = [int]$item
    if (($rule -eq 'lt' -and $number -lt $threshold) -or
        ($rule -eq 'gt' -and $number -gt $threshold) -or
        ($rule -eq 'ge' -and $number -ge $threshold)) {
        $flagged++
    }
}
[ordered]@{source=$source; readings=$active.Count; flagged=$flagged} | ConvertTo-Json -Compress
```

## Implementation explanation

The cutoff is 80 with comparison gt. A flagged observation means latency above baseline.

## Sample input data

The program embeds this synthetic input.

```json
{
  "project": "001575",
  "asset": "BRANCH-08",
  "metric": "p95 latency in milliseconds",
  "limit": 80,
  "comparison": "gt",
  "finding": "latency above baseline",
  "mode": "summary",
  "primary": [
    96
  ],
  "fallback": []
}
```

## Execution instructions

Save the source as `practice.ps1` and run `pwsh -NoProfile -File practice.ps1` from a terminal. In PowerShell, try `./practice.ps1 -Reading 2,4` to supply different readings.

## Example output

Illustrative excerpt for the synthetic sample.

```json
{
  "source": "primary",
  "readings": 1,
  "flagged": 1
}
```

## Testing and validation

PowerShell 7.5.4 on Linux executed the embedded script, matched the sample report, and rejected malformed input. The target Windows edition remains unverified.

```json
{
  "source": "primary",
  "readings": 1,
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

The project uses portable PowerShell with synthetic readings and does not modify the local machine.

## Learning outcomes

Practice performance baseline using Windows Server 2025 and check a repeatable usability improvement workflow in the branch office simulator scenario.

## Conclusion

The project records an observable performance baseline result for training case `BRANCH-08`.

[Back to the Windows Server 2025 project index](../README.md)
