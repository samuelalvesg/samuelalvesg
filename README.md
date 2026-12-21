# Samuel Gonçalves

**Automation & Software Engineer**

I work where industrial control systems meet software. 6+ years as an Automation Systems Analyst (PLC, SCADA/HMI, industrial networks, OT security, commissioning) on about 25 projects for sugar and ethanol, mining, agrochemical and solar plants, and industrial electrical design since 2013. B.Sc. in Control and Automation Engineering and B.Sc. in Software Engineering. Today I also build backend, edge and app software in C#/.NET, Rust and Flutter.

## Automation & OT

- **PLC & SCADA:** Rockwell (ControlLogix, Studio 5000, FactoryTalk View, ThinManager), Siemens (S7-1500, TIA Portal, WinCC), IEC 61131-3 (Ladder, FBD, ST, SFC), HMI design to ISA-101, FAT/SAT and commissioning
- **Protocols:** OPC UA, Modbus TCP/RTU, EtherNet/IP, Profinet, Profibus DP, IEC 61850, IEC 60870-5-104, KEPServerEX
- **Networks & security:** ring redundancy (HIPER-Ring, MRP, DLR, RSTP over fiber), VLANs, firewalls and Purdue-model segmentation following IEC 62443, VMware vSphere HA

Some of the work:

- Migrated the entire PLC and SCADA system of a large sugar and ethanol plant from Yokogawa to Rockwell, and moved remote I/O from DeviceNet to EtherNet/IP.
- Deployed high-availability SCADA with VMware vSphere HA at 3+ clients, cutting SCADA outages from hours to none.
- Connected OT data to IT: SCADA data into the ERP database, automatic power-generation reports in the cloud, OPC connectivity.
- Built redundant fiber-optic RSTP rings for the camera systems of 3 solar power plants.

## Software

- **Backend:** C#, ASP.NET Core on .NET 10, PostgreSQL, Redis, SignalR, gRPC, RabbitMQ/Kafka, OpenTelemetry, xUnit + Testcontainers
- **Edge:** Rust (Tokio, tonic, tokio-modbus, async-opcua), MQTT, SQLite, Arrow/Parquet
- **Apps:** Flutter & Dart for Android, iOS, web and desktop; Riverpod, GoRouter, Drift; Rust through FFI and WebAssembly
- **Infra & CI:** Docker, Kubernetes, GitHub Actions, Linux, Nginx

Projects:

- **Industrial IoT edge gateway** (Rust, private): collects data from PLCs and devices over Modbus TCP and OPC UA and publishes it over gRPC and MQTT, with a local historian. Load-tested from 500 to 1 million tags.
- **Operations app platform** (private): multi-tenant .NET 10 API with PostgreSQL and a Flutter monorepo of 4 apps on about 60 shared packages, with offline-first sync and a Rust core. 47 ADRs, 1,200+ backend tests.
- [**pillar_web_sw**](https://github.com/samuelalvesg/pillar_web_sw): release-scoped service worker generator that lets Flutter web apps open offline, with a kill switch for bad releases.
- [**pillar_ui**](https://github.com/samuelalvesg/pillar_ui): shared Flutter UI kit with responsive navigation shells for GoRouter.
- [**ci-images**](https://github.com/samuelalvesg/ci-images): multi-architecture Docker images with Flutter, Rust and .NET toolchains for GitHub Actions.
- [**gatehouse**](https://github.com/samuelalvesg/gatehouse): a team of AI agents and review gates you drop into a repository, extracted from a Flutter, .NET and Rust project.

Demos of the private projects on request.

## Contact

[LinkedIn](https://www.linkedin.com/in/samuel-agoncalves) · engsamuelgoncalves@outlook.com
