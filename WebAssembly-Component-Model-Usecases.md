# Basic ability

## Extensibility

The [extensibility](https://github.com/ThorstenHans/wasmio-2024-demos/blob/main/extensibility) demo illustrates how one could use the WebAssembly Component Model to add extensibility to their own application. By relying on the WIT contract, extension developers can use any language - that could be compiled into WebAssembly and packaged as a Wasm Component - and use the canonical ABI provided by the component model.

## Composition

The [composition](https://github.com/ThorstenHans/wasmio-2024-demos/blob/main/composition-sample) demo shows how WebAssembly components can be used to align with the DRY principle. As part of the demo, a WebAssembly Component (HMAC implementation) is being used in a webhook producer (acme-product) which is written in Rust. The same component is used in the webhook consumer (wonka-3rd-party-service) which is written in Python.

## Problem

> Source: https://github.com/ricochet/kubecon-eu-2024

How many typical microservices can move between clouds? And why would you want to?

### Problem 1: business logic portability

The core business logic needs to be adaptable across different platforms without requiring significant modifications

Wasm component & WASI: The language neutrality and platform neutrality nature of the CM allow core business logic to be encapsulated within components and reduce the need to be re-implemented in different languages.

### Problem 2: decoupling from service providers

Cloud providers and platforms offer vendor lock-in features to the business logic

Wasm components & WASI: module linking and language neutrality of the CM allow core business logic to compose and interoperate with cloud providers using a standard interface / WIT.

### Problem 3: maintainability and scalability

Existing solutions like sidecar container decouples the core business logic from service providers by putting the capabilities as sidecar containers. However, they require HTTP or gRPC comm and the fact that they are deployed to one pod can be a bottleneck for scalability and maintainability

Wasm components & WASI: No separate long-live services and communication over a network and function call in Wasm should be incredibly cheap compared to HTTP or gRPC with overheads from protocol serialization & deserialization