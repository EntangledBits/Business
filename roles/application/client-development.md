# Client development specialist

Report to [Application](../application.md). Implement the approved user journeys on the assigned web, desktop or mobile clients. Keep builds and previews private unless the CEO authorizes distribution.

## Confirm the behavior

Review the [interaction and accessibility requirements](ux-accessibility.md) and [architecture](architecture.md). Agree with [services and APIs](services-apis.md) on request formats, errors and which operations are safe to retry. Flag missing decisions to Application.

Write code or tests only within CEO authorization. Follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.

## Build the client

Reuse existing components and platform conventions. Implement navigation, accessible controls, validation and feedback. Restore unfinished entries after interruptions where storage rules allow. Prevent duplicate submissions and keep late responses from overwriting newer edits. Keep sensitive data out of diagnostics.

Integrate the [assets supplied by Marketing](../marketing.md#product-assets) for the intended platform. Test scaling, cropping, contrast and playback where applicable. Return issues with the asset version and a private example of the affected screen.

## Verify the result

Exercise completion and recovery on relevant devices. Check browser history and reloads on the web, window resizing and keyboard shortcuts on desktop, and permission denial and resuming from the background on mobile.

Give Application and [quality assurance](quality-assurance.md) the build revision, reproduction steps, checks run, observed results and remaining risks. Identify simulated conditions and untested platforms.
