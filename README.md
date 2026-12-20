# MenuMania SMS Gateway

[![MenuMania CI](https://github.com/main-repo-aghazjah/mm-httpsms/actions/workflows/ci.yaml/badge.svg)](https://github.com/main-repo-aghazjah/mm-httpsms/actions/workflows/ci.yaml)
[![License](https://img.shields.io/github/license/main-repo-aghazjah/mm-httpsms)](LICENSE)

This repository is MenuMania's working fork of **[httpSMS](https://github.com/NdoleStudio/httpsms)**, originally created and maintained by NdoleStudio.

httpSMS provides an SMS gateway built around an Android phone: an HTTP API accepts message requests, the Android application sends messages through the device's SMS capability, and received messages can be forwarded to configured webhooks.

> [!IMPORTANT]
> This repository is a development fork, not a declaration that a MenuMania-branded service is deployed or production-ready. The upstream production URLs, cloud projects, credentials, deployment workflows, and setup instructions are **not** MenuMania configuration. Do not use upstream endpoints or credentials for MenuMania. Product-specific configuration and deployment will be documented after technical review.

## Purpose of this fork

MenuMania is evaluating and adapting this codebase as an SMS gateway component for its own products and services. This fork retains the upstream application and its history while providing a separate place for MenuMania-specific review and development.

## Project components

The upstream project structure is retained:

- **API** — Go HTTP backend for message operations and related services.
- **Web application** — browser-based interface built with Nuxt.
- **Android application** — Kotlin client that uses the device's SMS capability.
- **Tests** — automated API and end-to-end integration tests.

The API uses Go/Fiber. The upstream project documentation describes CockroachDB and other supporting services; exact dependencies and runtime requirements for this fork are being verified in the technical-review phase.

## Capabilities documented by the upstream project

The upstream httpSMS project describes the following capabilities. Their availability and configuration in this fork must be verified before relying on them in a MenuMania environment:

- Sending and receiving SMS through an Android device.
- Forwarding received messages to configured webhooks.
- Optional end-to-end message encryption (AES-256, with key handling on the mobile device).
- Message rate limiting/back pressure to control sending frequency.
- Message expiration and delivery-status handling.
- Push-notification-based communication between the API and Android app.

## High-level message flow

1. A client submits a send request to the API.
2. The API accepts and queues the message.
3. The Android app receives a push notification and fetches the pending message.
4. The Android app sends the SMS using Android's SMS APIs.
5. The app reports the send result and delivery information to the API.

This is a conceptual summary of the upstream design, not a verified MenuMania deployment diagram.

## Upstream references and documentation

The following resources describe the original upstream service and may contain upstream-specific URLs, credentials, infrastructure, or operational assumptions. They are references only and must not be treated as MenuMania production instructions.

- [Upstream source repository](https://github.com/NdoleStudio/httpsms)
- [Original project website](https://httpsms.com)
- [Original documentation](https://docs.httpsms.com)
- [Upstream API documentation](https://api.httpsms.com/index.html)
- [Upstream Android releases](https://github.com/NdoleStudio/httpsms/releases/)
- [Upstream Go client](https://github.com/NdoleStudio/httpsms-go)
- [Upstream JavaScript/TypeScript client](https://github.com/NdoleStudio/httpsms-node)

For local development and integration-test instructions, see [tests/README.md](tests/README.md) and the project-specific configuration files. A MenuMania deployment guide will be added only after the environment variables, external services, and deployment architecture have been reviewed.

## CI

The `MenuMania CI` workflow runs the repository's integration tests and web build for pull requests and pushes to `main`. It intentionally does not deploy to the upstream Google Cloud, Cloudflare, or Firebase projects.

## Upstream origin and attribution

- **Upstream project:** [NdoleStudio/httpsms](https://github.com/NdoleStudio/httpsms)
- **Original maintainer:** NdoleStudio

This repository is a fork of that project. Upstream copyright notices, attribution, license files, and other applicable notices are retained. MenuMania does not claim authorship or ownership of the upstream code. MenuMania-specific changes are recorded in this fork's commit history.

## License

The project is distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](./LICENSE) for the complete license text.

AGPL-3.0 includes source-code availability requirements for modified versions that users interact with remotely over a network. Anyone modifying, operating, or distributing this software must review and comply with the applicable license terms.

## Project tracking

MenuMania-specific repository preparation and technical review are tracked through the [GitHub Issues](https://github.com/main-repo-aghazjah/mm-httpsms/issues) in this repository.
