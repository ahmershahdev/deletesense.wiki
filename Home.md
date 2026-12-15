<p align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/deletesense/main/site/public/assets/mark.svg"
    width="88" height="88" alt="DeleteSense logo">
</p>
<h1 align="center">DeleteSense</h1>
<p align="center">Preview Kubernetes deletion impact and guard against risky deletes.</p>
<p align="center">
  <a href="https://deletesense.ahmershah.dev/">Demo</a> ·
  <a href="https://github.com/ahmershahdev/deletesense/wiki/Installation">Installation</a> ·
  <a href="https://github.com/ahmershahdev/deletesense/wiki/Architecture">Architecture</a> ·
  <a href="https://github.com/ahmershahdev/deletesense/wiki/Operations">Operations</a> ·
  <a href="https://github.com/ahmershahdev/deletesense/wiki/Changelog">Changelog</a>
</p>

Start with the kubectl plugin to see what depends on an object and when a deletion could break it. Use the admission
webhook for watched dependency graphs, or the Kubewarden policy for direct references in clusters that run Kubewarden.

| If you want to | Go to |
| --- | --- |
| Install the CLI, webhook, or policy | [Installation](Installation) |
| Understand how deletion impact is calculated | [Architecture and data model](Architecture) |
| Interpret results and enable enforcement | [Operations](Operations) |
| See what shipped | [Changelog](Changelog) |
| Review implementation status | [Project roadmap](https://github.com/ahmershahdev/deletesense/blob/main/docs/roadmap.md) |

## Packages on Artifact Hub

| [Krew plugin][catalog-krew] | [Helm chart][catalog-helm] | [Kubewarden policy][catalog-policy] |
| --- | --- | --- |
| [![DeleteSense Krew logo](https://raw.githubusercontent.com/ahmershahdev/deletesense/main/docs/media/package-logos/krew.svg)][catalog-krew] | [![DeleteSense Helm logo](https://raw.githubusercontent.com/ahmershahdev/deletesense/main/docs/media/package-logos/helm.svg)][catalog-helm] | [![DeleteSense Kubewarden logo](https://raw.githubusercontent.com/ahmershahdev/deletesense/main/docs/media/package-logos/kubewarden.svg)][catalog-policy] |
| Preview deletions with kubectl. | Deploy the admission webhook. | Protect direct references with Kubewarden. |

[catalog-krew]: https://artifacthub.io/packages/krew/deletesense-krew/deletesense
[catalog-helm]: https://artifacthub.io/packages/helm/deletesense-helm/deletesense
[catalog-policy]: https://artifacthub.io/packages/kubewarden/deletesense-kubewarden/deletesense

## Explore the website

The demo uses a sample checkout application to show when a deletion takes effect and which resource fields refer to it.
The screenshots show the sample running through the Cloudflare Worker.

| Secret · fails on restart | Service · immediately disruptive |
| --- | --- |
| ![Secret deletion preview with three dependent workloads](https://raw.githubusercontent.com/ahmershahdev/deletesense/main/docs/media/generated/secret-restart.png) | ![Service deletion preview with an Ingress backend reference](https://raw.githubusercontent.com/ahmershahdev/deletesense/main/docs/media/generated/service-impact.png) |
| **ConfigMap · degraded behavior** | **Installation guide** |
| ![ConfigMap deletion preview with an optional workload reference](https://raw.githubusercontent.com/ahmershahdev/deletesense/main/docs/media/generated/configmap-impact.png) | ![Website guide with Krew installation and first preview commands](https://raw.githubusercontent.com/ahmershahdev/deletesense/main/docs/media/generated/installation-guide.png) |

## Project walkthrough and write-ups

| Resource | What it covers |
| --- | --- |
| [Portfolio project](https://ahmershah.dev/projects/deletesense) | Screenshots, engineering decisions, and all three packages. |
| [Narrated walkthrough](https://ahmershah.dev/projects/deletesense/walkthrough-720.mp4) | The public impact preview and a recorded Secret deletion in kind. |
| [Technical article](https://ahmershah.dev/blogs/a-kubernetes-delete-can-succeed-while-the-next-pod-fails) | Why an existing Pod can stay Ready while a new Pod fails, and how to test both outcomes. |
| [Engineering case study](https://ahmershah.dev/blogs/deletesense-case-study-kubernetes-deletion-impact) | Reference modeling, incomplete reads, admission trade-offs, and lessons from publishing. |

## Maintainer

[Syed Ahmer Shah](https://ahmershah.dev/) maintains DeleteSense.
For project and package support, contact [support@ahmershah.dev](mailto:support@ahmershah.dev).
