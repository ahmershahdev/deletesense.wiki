# Install DeleteSense

| Tool | Requirements | Start here |
| --- | --- | --- |
| kubectl plugin | kubectl, kubeconfig, and access to the target metadata and reference sources | Preview one deletion |
| Webhook | Kubernetes, Helm, and a trusted TLS certificate or cert-manager issuer | Start in warn mode |
| Kubewarden policy | A Kubewarden PolicyServer with the required context permissions | Start in monitor mode |

## kubectl plugin

Install [Krew](https://krew.sigs.k8s.io/docs/user-guide/setup/install/) and add the DeleteSense index once.

~~~sh
kubectl krew index add deletesense https://github.com/ahmershahdev/deletesense.git
kubectl krew install deletesense/deletesense
kubectl deletesense secret/checkout-token -n shop
~~~

Use the current kubeconfig context or pass **--context**. Substitute a resource and namespace you can read.
Use **--output json** for automation.

For a manual installation, download the archive for your platform along with the checksums and Sigstore bundle.
Follow the [verification guide](https://github.com/ahmershahdev/deletesense/blob/main/docs/distribution.md#verify-a-download).
Extract the verified executable to a directory on your PATH.

## Admission webhook

Use the [Helm install guide](https://github.com/ahmershahdev/deletesense/blob/main/charts/deletesense/README.md)
to choose a TLS Secret or an existing cert-manager issuer. The chart starts the webhook in warn mode and
configures Kubernetes to allow the request if the webhook is unreachable.

## Kubewarden policy

The [admission guide](https://github.com/ahmershahdev/deletesense/blob/main/docs/admission.md#start-kubewarden-in-monitor-mode)
has the signed policy digest, Cosign command, and monitor-mode setup. The policy checks direct references to
Secrets, ConfigMaps, and Services. See [Operations](Operations) before enabling enforcement.
