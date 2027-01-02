# Polaris

Open-source embedded Linux platform for **Renesas RZ/G2L**, from [SOCCENTRIC](https://github.com/Soccentric). It covers the whole path from board to fleet: Yocto image, hardware abstraction layer, on-device services, test server, dashboard, Python SDK and cloud management.

**Project site:** https://soccentric-polaris.github.io/ · **Target:** Renesas RZ/G2L

## Start here

| If you want to | Go to |
|---|---|
| Build and flash an image | [Polaris-OS: getting started](https://github.com/soccentric-polaris/Polaris-OS/blob/master/docs/getting-started.md) |
| Use or extend the hardware APIs | [Polaris-HAL: getting started](https://github.com/soccentric-polaris/Polaris-HAL/blob/master/docs/getting-started.md) |
| Collect and view test results | [Polaris-Server: getting started](https://github.com/soccentric-polaris/Polaris-Server/blob/master/docs/getting-started.md) |
| Script a board from Python | [Polaris-PySDK: getting started](https://github.com/soccentric-polaris/Polaris-PySDK/blob/master/docs/getting-started.md) |
| Look at the board design | [Polaris-Hardware-Reference-Design](https://github.com/soccentric-polaris/Polaris-Hardware-Reference-Design) |

## How it fits together

```mermaid
flowchart LR
  PySDK["Polaris-PySDK"] -->|gRPC| Client["Polaris-Client"]
  Client["Polaris-Client"] -->|gRPC results| Server["Polaris-Server"]
  Dashboard["Polaris-Dashboard"] -->|REST| Server["Polaris-Server"]
  Client["Polaris-Client"] -->|built on| HAL["Polaris-HAL"]
```

Only connections confirmed in the code are drawn. Server and PySDK generate their gRPC code from the HAL `protos/`, and `Polaris-OS` builds the image through `meta-polaris`.

## Repositories

### Image build

| Repository | What it does |
|---|---|
| [Polaris-OS](https://github.com/soccentric-polaris/Polaris-OS) | Yocto/kas build that produces the Linux image, SDK and SWUpdate (OTA) packages |
| [meta-polaris](https://github.com/soccentric-polaris/meta-polaris) | Yocto layer with the Polaris recipes and images. It builds Client, HAL, Configuration |

### On the device

| Repository | What it does |
|---|---|
| [Polaris-HAL](https://github.com/soccentric-polaris/Polaris-HAL) | C++ hardware abstraction and validation library; holds the Protobuf/gRPC contracts (`protos/`) |
| [Polaris-Client](https://github.com/soccentric-polaris/Polaris-Client) | C++ daemon on the board: runs hardware tests through the HAL, streams results to the server and serves `HalService` |
| [Polaris-Configuration](https://github.com/soccentric-polaris/Polaris-Configuration) | WebConfig: on-device configuration daemon (`webconfigd`) with a web UI |
| [Polaris-Instrumentation](https://github.com/soccentric-polaris/Polaris-Instrumentation) | On-device management and observability: the `istate` hub and its spoke daemons |

### Server, tools and fleet

| Repository | What it does |
|---|---|
| [Polaris-Server](https://github.com/soccentric-polaris/Polaris-Server) | C++ backend that collects results from devices and stores them in PostgreSQL |
| [Polaris-Dashboard](https://github.com/soccentric-polaris/Polaris-Dashboard) | Next.js operator console for runs, results, logs and reports |
| [Polaris-PySDK](https://github.com/soccentric-polaris/Polaris-PySDK) | Typed Python client (`polaris-sdk`) for running hardware tests from your own machine |
| [Polaris-HQ](https://github.com/soccentric-polaris/Polaris-HQ) | Fleet management: API, agent gateway and web app |

### Hardware

| Repository | What it is |
|---|---|
| [Polaris-Hardware-Reference-Design](https://github.com/soccentric-polaris/Polaris-Hardware-Reference-Design) | RZ/G2L SMARC 2.1 carrier board and DIN-rail aluminium enclosure, revision A (KiCad, FreeCAD) |

### Website

| Repository | What it is |
|---|---|
| [soccentric-polaris.github.io](https://github.com/soccentric-polaris/soccentric-polaris.github.io) | Source of the project site |

## Current status

- No device-side client for Polaris-HQ has been confirmed yet.
- Polaris-OS includes the Polaris-Instrumentation layer but does not yet add the package to the image.

## Contributing and support

- **Bugs and ideas:** open an issue in the repository concerned, before starting significant work.
- **Pull requests:** fork, branch from `master`, keep each one to a single change, and say how you tested it. See the [contributing guide](https://github.com/soccentric-polaris/.github/blob/master/CONTRIBUTING.md). SOCCENTRIC may ask you to sign a contributor license agreement before merging.
- **Security problems:** do not open a public issue. Follow the [security policy](https://github.com/soccentric-polaris/.github/blob/master/SECURITY.md).
- **Contact:** hello@soccentric.com

## License

Free under AGPL-3.0 for personal use, education, research and prototyping; for closed-source products, contact info@soccentric.com for a production license. Software is dual licensed: [AGPL-3.0-only](https://github.com/soccentric-polaris/.github/blob/master/LICENSE), or a [proprietary license](https://github.com/soccentric-polaris/.github/blob/master/LICENSE-PROPRIETARY.md) for use on other terms, such as keeping your source closed. The hardware design repositories state their own license. Third-party code keeps its own license.
