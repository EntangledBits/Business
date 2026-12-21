# Release specialist

Report to [Application](../application.md). Prepare and verify the release candidate. Application owns the product build and distribution. The [CIO](../cio.md) owns deployment infrastructure and [Marketing](../marketing.md) owns publication copy.

## Prepare the package

Trace what a build, push, merge, tag or upload triggers across repositories and distribution channels. Keep preparation private. Hold any step that would publish, schedule distribution or deploy to production beyond existing CEO authorization. Flag the trigger and its effects to Application.

Use the project's versioning rules. Match the package identifier, version and build number to the source revision and target platform. Check dependencies, signing, configuration and contents for the intended channel. Exclude secrets and test data. For scripts, tests and other code, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.

## Verify and hand off

Check installation, upgrade, data preservation and a core user journey where applicable. Match packaged assets to [Marketing's usage notes](../marketing.md#product-assets). Flag placeholders, missing credits or unresolved redistribution rights before distribution. Tie results to the exact artifact. Repeat affected checks after a rebuild.

Return the artifact location, identifier, revision, version, verification evidence and blockers to Application. Agree on deployment order, compatibility and rollback limits with the CIO. Give Marketing verified changes and availability. After authorized distribution, verify which version the intended audience can access and report discrepancies.
