## Architecture

```mermaid
flowchart LR
    Operator["kubectl deletesense"] --> CLI["Rust CLI"]
    API["Kubernetes API server"] -->|DELETE admission review| Webhook["Axum webhook"]
    API -->|DELETE admission review| Kubewarden["Kubewarden policy server"]
    CLI -->|Read metadata and list sources| API
    API -->|Watch dependency sources| Webhook
    CLI --> Engine["Reference extractors and dependency graph"]
    Webhook --> Engine
    Kubewarden --> Policy["DeleteSense WASM policy"]
    Policy -->|Direct checks through context reads| Kubewarden
```

### Dependency data model

The engine keeps this graph in memory. Each link records the referring object, referenced object, field path, and effect.

```mermaid
erDiagram
    RESOURCE_ID ||--o{ DEPENDENCY_LINK : "refers from"
    RESOURCE_ID ||--o{ DEPENDENCY_LINK : "refers to"
    RESOURCE_ID {
        string kind PK
        string namespace PK
        string name PK
    }
    DEPENDENCY_LINK {
        ResourceId from
        ResourceId to
        string field
        Effect effect
    }
```

### Stack

| Component | Technology |
| --- | --- |
| Reference engine | Rust, petgraph, Kubernetes typed resources |
| CLI | clap, kube-rs, Tokio |
| Admission webhook | Axum, Tokio, kube-rs, Helm, Prometheus metrics |
| Kubewarden policy | Kubewarden Policy SDK, WebAssembly with WASI |
| Demo website | HTML, CSS, JavaScript, Cloudflare Workers, Playwright |
| Integration and release | kind, kwctl, GitHub Actions, Sigstore Cosign, GHCR |

## How an impact report is built

1. Extract typed links from supported Kubernetes objects.
2. Look up the deletion target and find incoming references. Each field retains its own effect.
3. Report matched links and any reads that were incomplete. The webhook can also follow the watched graph transitively.

The CLI uses metadata-only requests for Secrets. The webhook watches dependency sources, and the Kubewarden
policy queries direct references with context-aware calls. See the
[reference guide](https://github.com/ahmershahdev/deletesense/blob/main/docs/references.md) for field-level coverage.
