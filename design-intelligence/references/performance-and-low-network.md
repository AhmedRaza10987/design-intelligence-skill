# Performance and Low Network

## Design targets

- Low-end Android devices.
- Older supported browsers.
- Limited memory and CPU.
- 2G and slow 3G.
- Unstable internet.
- Slow server responses.

## What to inspect

- Initial page load.
- Time to main task.
- CSS and JavaScript weight.
- Images and fonts.
- API response time.
- Long-running tasks.
- Memory use.
- DOM size.
- Layout shifts.
- Repeated rendering.
- Navigation speed.
- Form responsiveness.
- Large tables.
- Loading and retry behavior.

## Evidence labels

Clearly label every claim as one of:

- Measured: from a real tool or test.
- Calculated: derived from known values.
- Estimated: a reasoned guess.
- Not verified: could not be checked.

Never claim an estimated improvement is a measured result.

## Rules

- Use real measurements when tools are available.
- Do not add heavy assets without justification.
- Prefer fewer, smaller requests.
- Avoid large DOM trees.
- Avoid repeated re-rendering.
- Provide loading and retry states.
- Do not block the main task on non-essential assets.
- Project-specific performance budgets belong in adapters.