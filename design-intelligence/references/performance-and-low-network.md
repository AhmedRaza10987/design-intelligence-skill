# Performance and Low Network

## Design targets

Consider the real devices, browsers, network conditions, and server capacity used by the product:

- Low-end phones and computers.
- Older supported browsers and operating systems.
- Limited memory, CPU, storage, or battery.
- 2G, slow 3G, and unstable internet where relevant.
- Slow server, API, or database responses.
- Long sessions and repeated daily use.

Do not assume every project has the same target device or network. Confirm the supported environment during discovery.

## What to inspect

- First load and repeat load.
- Time to the user's main task.
- Navigation and interaction responsiveness.
- CSS, JavaScript, native bundle, and other asset weight.
- Image and font size and loading behavior.
- Number and size of network requests.
- API, server, and database response time where measurable.
- Long-running tasks and main-thread blocking where applicable.
- Memory use and long-session behavior.
- Layout shifts and repeated rendering.
- Large lists, tables, and data-heavy screens.
- Form responsiveness and input preservation.
- Loading, timeout, offline, and retry behavior.

## Practical improvements to consider

Choose only changes that fit the project's platform and architecture:

- Resize images to the size they are actually displayed.
- Compress images and use suitable modern formats when supported.
- Avoid shipping unnecessarily large images, fonts, or media.
- Lazy-load non-essential content that is outside the initial view.
- Do not lazy-load content required for the first meaningful screen or immediate task.
- Reduce unnecessary requests and combine work only when it improves the real request pattern.
- Cache stable assets and data with correct freshness and invalidation rules.
- Avoid repeatedly downloading unchanged resources.
- Defer non-essential scripts and third-party services when the platform supports it.
- Reduce unused code and large dependencies.
- Render or load long lists in a way that fits the platform and measured need.
- Show essential content and usable controls before decorative content.
- Preserve user input when requests fail.
- Retry only when the operation is safe. Use idempotency or unique request identifiers when the existing architecture supports them.
- Never introduce offline transactions, background synchronization, or stale business data without architecture, security, and data-integrity review.

## Measurement method

Use the tools available to the project. Depending on the platform, this may include browser network throttling, CPU throttling, Lighthouse, Core Web Vitals, native profiling tools, real-device tests, and server/API timing.

Where possible, compare:

- First load versus repeat load.
- Normal network versus throttled or unstable network.
- Normal device versus low-end device or CPU throttling.
- Time to the first useful content.
- Time to complete the main user task.
- Asset and request totals.
- API/server response time.
- Layout shifts, long tasks, and memory.
- Form submission and recovery time.

Do not use a lab score as a substitute for real-user or real-device evidence. State the test conditions.

## Evidence labels

Clearly label every performance claim as one of:

- Measured — obtained from an actual tool, test, or observation.
- Calculated — derived from known measurements or values.
- Estimated — a reasoned prediction, not a test result.
- NOT VERIFIED — could not be checked.

Never claim an estimated improvement is a measured result. Do not invent a baseline or performance budget.

## Rules

- Measure before and after when possible.
- Do not add heavy assets or libraries without a clear benefit.
- Do not block the main task on non-essential assets.
- Keep loading, empty, error, offline, and retry states understandable.
- Keep caching consistent with data freshness, permissions, and privacy.
- Do not sacrifice security or correctness for speed.
- Project-specific performance budgets and known constraints belong in adapters.
