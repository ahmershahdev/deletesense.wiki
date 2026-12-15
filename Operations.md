# Operate DeleteSense

## Preview and interpret impact

~~~sh
kubectl deletesense secret/checkout-token -n shop
kubectl deletesense service/checkout -n shop --output json
kubectl deletesense namespace/shop
~~~

| Effect | When to expect an impact |
| --- | --- |
| Now | Existing users of the resource can be affected immediately. |
| On restart | A workload can keep running until a new Pod needs the missing reference. |
| Degraded | An optional dependency can disappear while the workload continues with reduced functionality. |

| Exit code | Meaning |
| --- | --- |
| 0 | All required reads succeeded and there were no supported references. |
| 1 | All required reads succeeded and at least one reference was found. |
| 2 | At least one required read was incomplete. Verified links still appear in the report. |
| 3 | Invalid usage, a missing target, or another operational error. |

Use the [reference guide](https://github.com/ahmershahdev/deletesense/blob/main/docs/references.md) to see which
kind and field combinations are covered. The CLI accepts a JSON **--rules** file for custom resources.

## Roll out enforcement

Start in warn mode and monitor decisions in the target namespaces. When you are ready to enforce, opt in for a
namespace explicitly.

~~~sh
kubectl label namespace shop deletesense.ahmershah.dev/mode=block
~~~

The webhook can block known direct **now** and **on-restart** effects. Incomplete reads, degraded effects, dry runs,
and cluster-scoped deletes produce warnings. Kubernetes cleanup paths remain allowed.

The annotation **deletesense.ahmershah.dev/override-reason** takes a non-empty reason up to 1,024 bytes. The webhook
records the reason and the requesting identity in the admission audit annotations when it applies the override.

Scrape **/metrics** for warning, block, override, and graph freshness metrics. Use **/livez** and **/readyz** for
health checks. The [admission guide](https://github.com/ahmershahdev/deletesense/blob/main/docs/admission.md) covers
the full rollout and the difference between webhook and Kubewarden coverage.
