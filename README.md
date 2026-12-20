# MenuMania SMS Gateway

This repository is MenuMania's working fork of **[httpSMS](https://github.com/NdoleStudio/httpsms)**, originally created and maintained by NdoleStudio.

httpSMS provides an SMS gateway built around an Android phone: an HTTP API accepts message requests, the Android application sends messages through the device's SMS capability, and received messages can be forwarded to configured webhooks.

## Purpose of this fork

MenuMania is evaluating and adapting this codebase as an SMS gateway component for its own products and services.

This is a development repository. The fork is not, by itself, a declaration that a MenuMania-branded service is deployed or production-ready. Product-specific configuration, integrations, deployment targets, and operational procedures are being reviewed separately before use.

## Project components

The fork currently retains the upstream project structure and technologies. At a high level, it includes:

- **API** — HTTP backend for message operations and related services.
- **Web application** — browser-based interface.
- **Android application** — device-side SMS client.
- **Tests** — automated and integration test resources.

Detailed architecture, dependencies, configuration points, and build/test instructions will be documented as the MenuMania-specific technical review progresses. Existing upstream deployment instructions must not be treated as MenuMania production deployment instructions.

## Upstream origin and attribution

- **Upstream project:** [NdoleStudio/httpsms](https://github.com/NdoleStudio/httpsms)
- **Original project website:** [https://httpsms.com](https://httpsms.com)
- **Upstream documentation:** [https://docs.httpsms.com](https://docs.httpsms.com)

This repository is a fork of that project. The upstream authors' copyright notices, attribution, license files, and other applicable notices are retained. MenuMania does not claim authorship or ownership of the upstream code.

MenuMania-specific changes will be distinguishable through this repository's commit history and documentation.

## License

The project is distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](./LICENSE) for the complete license text.

In particular, AGPL-3.0 includes source-code availability requirements for modified versions that users interact with remotely over a network. Anyone modifying, operating, or distributing this software must review and comply with the applicable license terms.

## Project tracking

MenuMania-specific repository preparation and technical review are tracked through the [GitHub Issues](https://github.com/main-repo-aghazjah/mm-httpsms/issues) in this repository.
