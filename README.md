<p align="center">INTEGRATION CONCEPT · EARLY STAGE</p>

<h1 align="center">Chatwoot ↔ Botpress</h1>

<p align="center">Initial repository for a proposed connection between a shared support inbox and a conversational bot.</p>

<p align="center"><a href="README.es.md">Leer en español</a></p>

**Planned stack: Node.js · Express · node-fetch**

## Current contents

The file [`chatwoot-botpress-bridge`](chatwoot-botpress-bridge) contains a JSON dependency manifest. It declares Express, node-fetch and a start command pointing to `index.js`.

**The repository does not yet contain `index.js` or a working bridge.** The manifest also has not been named `package.json`. This is an initial project scaffold, not a runnable integration or a client case study.

## Intended direction

```mermaid
flowchart LR
    A["Chatwoot inbox"] -. "planned webhook" .-> B["Bridge service"]
    B -. "planned API call" .-> C["Botpress"]
    C -. "planned response" .-> B
    B -. "planned reply" .-> A
```

The diagram describes a possible architecture, not implemented behaviour. Message routing, authentication, retries and loop prevention remain to be built. No external accounts are connected by this repository.

## About this update

This documentation makes the current scope explicit. No implementation, deployment or account configuration has been added.
