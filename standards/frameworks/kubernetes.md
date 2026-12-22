# Kubernetes conventions

Apply these rules to Kubernetes YAML, rendered manifests and workload operations, including Azure Kubernetes Service (AKS), alongside the [shared engineering standards](../engineering.md). Use the [Docker guide](docker.md) when changing image builds.

## Workloads, routes and storage

- Check API versions and resource scope against the target cluster. Keep Deployment selectors stable and match them to Pod template labels. Verify that the image supports the OS and architecture of every eligible node pool, especially in mixed AMD64 and ARM64 clusters.
- Match resource requests, limits and rollout strategy to workload needs and available capacity. Use readiness to control traffic, startup probes for slow initialization and liveness only for failures a restart can resolve. Allow time for graceful termination.
- Scope the service account and permissions to the workload. Reference secrets through the project's approved mechanism. Keep secret values out of manifests, rendered diffs and diagnostics.
- Trace each Ingress host and path through the intended controller, TLS configuration and backend Service port. Follow the Service selector to the intended Pods and resolve `targetPort` to the actual listener. Check for unintended exposure through Service types or controller settings.
- Check each persistent volume claim's storage class, access mode, topology and mount path against the rollout strategy. `ReadWriteOnce` can allow multiple Pods on one node. Check concurrent writers, reclaim policy and recovery before replacing a claim or changing storage.

## Scheduled and one-time work

- Set the CronJob schedule, time zone, overlap policy and missed-run handling deliberately. Bound Job retries and execution time. Make duplicate execution safe because a scheduled run can be missed or repeated.
- Before an authorized one-time run, check active and upcoming runs. The CronJob's concurrency policy does not prevent overlap with a manual Job. Use a shared lock or deduplicate work when overlap could cause harm. Create a uniquely named Job from the verified CronJob template without changing the schedule.
- Track that Job to completion or failure within a deadline and verify the intended result. After a timeout, check the original Job and any side effects before retrying.

## Testing and rollout

- Render each affected configuration locally with synthetic values. Validate against local schemas for the target version and test cross-resource references. For example, a Service with a valid but mismatched selector should fail a routing test. Simulate overlapping manual and scheduled runs and check for duplicate effects.
- Keep offline checks independent of cluster credentials. Server dry runs and `kubectl diff` contact the cluster. Before live operations, verify authorization, context, namespace and target resources. For AKS, also check the tenant, subscription, resource group and cluster identity.
- For an approved rollout, record the previous version, rollback trigger and recovery steps. Watch the intended Deployment revision with a finite timeout. Check the running image, ready endpoints and user-visible behavior. A Deployment rollback does not restore data or independently changed configuration.

See Kubernetes guidance on [rollout status](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/), [persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), [CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) and [creating a Job from a CronJob](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_job/).
