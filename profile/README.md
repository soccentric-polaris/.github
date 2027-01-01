# Polaris

Open-source embedded Linux platform for **Renesas RZ/G2L**, from [SOCCENTRIC](https://github.com/Soccentric).

Polaris-OS builds the device image from meta-polaris. On the device, Polaris-Client uses Polaris-HAL to check the hardware and reports to Polaris-Server, which Polaris-Dashboard displays. Polaris-Configuration and Polaris-Instrumentation manage the device, and Polaris-HQ manages a fleet.

Start with [Polaris-OS](https://github.com/soccentric-polaris/Polaris-OS), which builds and flashes the image. Its README lists the known gaps.

Project site: https://soccentric-polaris.github.io/

## Repositories

| Repository | Purpose |
|---|---|
| [Polaris-OS](https://github.com/soccentric-polaris/Polaris-OS) | Builds the Linux image, SDKs and update packages (Yocto, kas) |
| [meta-polaris](https://github.com/soccentric-polaris/meta-polaris) | Yocto layer with the image recipes and board configuration |
| [Polaris-HAL](https://github.com/soccentric-polaris/Polaris-HAL) | Hardware abstraction library and gRPC definitions (C++) |
| [Polaris-Client](https://github.com/soccentric-polaris/Polaris-Client) | On-device client that runs hardware checks (C++) |
| [Polaris-Server](https://github.com/soccentric-polaris/Polaris-Server) | Collects and manages test data (C++, PostgreSQL) |
| [Polaris-Dashboard](https://github.com/soccentric-polaris/Polaris-Dashboard) | Web console for the server |
| [Polaris-PySDK](https://github.com/soccentric-polaris/Polaris-PySDK) | Python SDK for the client |
| [Polaris-Configuration](https://github.com/soccentric-polaris/Polaris-Configuration) | WebConfig, the on-device configuration service |
| [Polaris-Instrumentation](https://github.com/soccentric-polaris/Polaris-Instrumentation) | On-device management and observability services |
| [Polaris-HQ](https://github.com/soccentric-polaris/Polaris-HQ) | Fleet management |
| [Polaris-Hardware-Reference-Design](https://github.com/soccentric-polaris/Polaris-Hardware-Reference-Design) | Reference board and enclosure |

## Licensing

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

Contributions are welcome: see the [contributing guide](https://github.com/soccentric-polaris/.github/blob/master/CONTRIBUTING.md). Report security problems as described in the [security policy](https://github.com/soccentric-polaris/.github/blob/master/SECURITY.md), not in a public issue.
