# kyverno-authz

A flexible authorization service that enforces Kyverno policies for **Envoy proxies** and **plain HTTP services**. This authz server enables you to apply Kyverno's powerful policy engine to secure and control access to your APIs and services.

## Overview 

The Kyverno Authz Server provides authorization capabilities in two modes:

### 🔌 Envoy Integration
Integrates with [Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/what_is_envoy)'s [External Authorization filter](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/security/ext_authz_filter.html) (v1.7.0+) to make authorization decisions based on Kyverno policies. Perfect for service mesh architectures and API gateway deployments.

### 🌐 HTTP Authorization Server
Works as a standalone HTTP authorization server that can protect any HTTP service. Your application forwards authorization requests to the authz server, which evaluates them against Kyverno policies and returns allow/deny decisions.

**WARNING: ⚠️ kyverno-authz is in development stage.**

## 📙 Documentation

Installation and reference documents are available [here](https://kyverno.github.io/kyverno-authz)

👉 **[Quick Start](https://kyverno.github.io/kyverno-authz/latest/quick-start/)**

👉 **[Kubernetes Installation](https://kyverno.github.io/kyverno-authz/latest/quick-start/kube-install/)**

👉 **[Local Installation](https://kyverno.github.io/kyverno-authz/latest/quick-start/local-install/)**

## Feature requests

See the [open enhancement issues](https://github.com/kyverno/kyverno-authz/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) for proposed features and their discussions.

## 🙋‍♂️ Getting Help

We are here to help!

👉 For feature requests and bugs, file an [issue](https://github.com/kyverno/kyverno-authz/issues).

👉 For discussions or questions, join the [Kyverno Slack channel](https://slack.k8s.io/#kyverno).

👉 To get notified on updates ⭐️ [star this repository](https://github.com/kyverno/kyverno-authz/stargazers).

## ➕ Contributing

Thanks for your interest in contributing to Kyverno! Here are some steps to help get you started:

✔ Look through the [good first issues](https://github.com/kyverno/kyverno-authz/labels/good%20first%20issue) list. Add a comment with `/assign` to request the assignment of the issue.

✔ Check out the Kyverno [Community page](https://kyverno.io/community/) for other ways to get involved.

## License

Copyright 2023, the Kyverno project. All rights reserved. kyverno-authz is licensed under the [Apache License 2.0](LICENSE).
