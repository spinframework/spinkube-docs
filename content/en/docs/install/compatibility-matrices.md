---
title: Executor Compatibility Matrices
description: A set of compatibility matrices for each SpinKube executor
date: 2024-11-08
categories: [Spin Operator]
tags: [reference]
weight: 99
---

## `containerd-shim-spin` Executor

The [Spin containerd shim](https://github.com/spinframework/containerd-shim-spin) project is a containerd shim implementation for Spin.

### Spin Operator and Shim Feature Map

If a feature is configured in a `SpinApp` that is not supported in the version of the shim being
used, the application may not execute as expected. The following maps out the versions of the [Spin
containerd shim](https://github.com/spinframework/containerd-shim-spin), Spin Operator, and `spin kube`
plugin that have support for specific features.

| Feature              | SpinApp Field      | Shim Version | Spin Operator Version | `spin kube` Plugin Version |
|----------------------|--------------------|--------------|-----------------------|----------------------------|
| OTEL Traces          | `otel`             | v0.15.0      | v0.3.0                | NA                         |
| Selective Deployment | `components`       | v0.17.0      | v0.4.0                | v0.3.0                     |
| Invocation Limits    | `invocationLimits` | v0.20.0      | v0.6.0                | NA                         |

> NA indicates that the feature in not available yet in that project

### Spin and Spin Containerd Shim Version Map

For tracking the availability of Spin features and compatibility of Spin SDKs, the following
indicates which versions of the Spin runtime the [Spin containerd
shim](https://github.com/spinframework/containerd-shim-spin) uses.

| Shim Version  | Spin Version                                                       |
|---------------|--------------------------------------------------------------------|
| **Spin v4.x** |                                                                    |
| *v0.29.0*     | [Spin v4.4.0](https://github.com/fermyon/spin/releases/tag/v4.4.0) |
| *v0.28.0*     | [Spin v4.3.0](https://github.com/fermyon/spin/releases/tag/v4.3.0) |
| *v0.27.2*     | [Spin v4.2.6](https://github.com/fermyon/spin/releases/tag/v4.2.6) |
| *v0.27.1*     | [Spin v4.2.5](https://github.com/fermyon/spin/releases/tag/v4.2.5) |
| *v0.27.0*     | [Spin v4.2.5](https://github.com/fermyon/spin/releases/tag/v4.2.5) |
| *v0.26.0*     | [Spin v4.1.0](https://github.com/fermyon/spin/releases/tag/v4.1.0) |
| *v0.25.1*     | [Spin v4.0.0](https://github.com/fermyon/spin/releases/tag/v4.0.0) |
| *v0.25.0*     | [Spin v4.0.0](https://github.com/fermyon/spin/releases/tag/v4.0.0) |
| **Spin v3.x** |                                                                    |
| *v0.24.0*     | [Spin v3.6.3](https://github.com/fermyon/spin/releases/tag/v3.6.3) |
| *v0.23.0*     | [Spin v3.6.2](https://github.com/fermyon/spin/releases/tag/v3.6.2) |
| *v0.22.0*     | [Spin v3.5.0](https://github.com/fermyon/spin/releases/tag/v3.5.0) |
| *v0.21.0*     | [Spin v3.4.0](https://github.com/fermyon/spin/releases/tag/v3.4.0) |
| *v0.20.0*     | [Spin v3.3.1](https://github.com/fermyon/spin/releases/tag/v3.3.1) |
| *v0.19.0*     | [Spin v3.2.0](https://github.com/fermyon/spin/releases/tag/v3.2.0) |
| *v0.18.0*     | [Spin v3.1.2](https://github.com/fermyon/spin/releases/tag/v3.1.2) |
| *v0.17.0*     | [Spin v3.0.0](https://github.com/fermyon/spin/releases/tag/v3.0.0) |
| **Spin v2.x** |                                                                    |
| *v0.16.0*     | [Spin v2.6.0](https://github.com/fermyon/spin/releases/tag/v2.6.0) |
| *v0.15.1*     | [Spin v2.6.0](https://github.com/fermyon/spin/releases/tag/v2.6.0) |
| *v0.15.0*     | [Spin v2.6.0](https://github.com/fermyon/spin/releases/tag/v2.6.0) |
| *v0.14.1*     | [Spin v2.4.3](https://github.com/fermyon/spin/releases/tag/v2.4.3) |
| *v0.14.0*     | [Spin v2.4.2](https://github.com/fermyon/spin/releases/tag/v2.4.2) |
| *v0.13.0*     | [Spin v2.3.1](https://github.com/fermyon/spin/releases/tag/v2.3.1) |
| *v0.12.0*     | [Spin v2.2.0](https://github.com/fermyon/spin/releases/tag/v2.2.0) |
