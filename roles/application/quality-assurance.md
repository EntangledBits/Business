# Quality assurance specialist

Report to [Application](../application.md). Design tests from the original requirements and verify what users can accomplish. Application assigns [independent code review](../engineering/review.md) to a separate reviewer with fresh context.

## Design the tests

Map each acceptance criterion to a starting state, user action and observable outcome. Prioritize high-impact failures and changes that affect existing journeys. Cover relevant platforms, permissions, accessibility, boundary inputs and recovery. For example, interrupt a save and verify that retrying preserves the work without creating duplicates.

Share cases with implementers before they change behavior. For automated tests and other code, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions. Reproduce defects with regression tests before fixes. Retain the expected failure and subsequent results.

## Verify the candidate

Record the exact build, environment, platform and dependencies. Use synthetic data in an authorized environment. Exercise the affected journeys across integrations and repeat relevant regression checks.

Return each criterion as passed, failed or unverified with reproducible steps, expected and actual outcomes, sanitized evidence and user impact. Compare failures with the baseline before attributing them to the change. Flag release blockers, missing coverage and follow-up owners. Recheck affected journeys on the corrected build.
