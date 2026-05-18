<p align="center">
  <img src="https://iot.kioskterminal.net/happyiot_logo_square.png" alt="HappyIoT logo" width="280">
</p>
<p align="center">
  <strong>Managed IoT integration and reporting for the housing sector.</strong>
</p>

---

## Overview

HAPPYIoT is a managed IoT platform and service model developed by
[Social Telecoms CIC](https://www.socialtelecoms.org.uk) for housing providers
and related organisations.

The platform is designed to help organisations collect, normalise, monitor and
route operational data from connected devices across multiple sites. It supports
IoT adoption without requiring every device, network, property type or internal
workflow to fit a single vendor pattern.

This public repository is intentionally high level. It describes the technical
shape of HAPPYIoT without publishing production source code, deployment details,
customer data, device credentials, supplier-specific configuration or internal
integration logic.

---

## Repository Scope

This repository is intended to provide:

- A public technical overview of the HAPPYIoT approach
- A safe description of the platform boundaries and operating model
- Shared language for conversations with technical, operational and procurement
  teams
- Future public documentation that does not expose sensitive implementation
  details

HAPPYIoT development is active on GitHub, but the production codebase and
engineering repositories are private. This public repository is limited to safe,
non-sensitive documentation.

This repository does not contain:

- Production application code
- Live infrastructure, network or deployment configuration
- Device credentials, API keys, connection strings or secrets
- Customer, tenant, property or asset data
- Vendor-specific integration mappings
- Security controls detailed enough to weaken the platform

---

## Technical Model

At a high level, HAPPYIoT is organised around five platform responsibilities:

| Layer | Public Description |
| --- | --- |
| Device and site connectivity | Bringing data from installed devices and site-level connectivity into a managed IoT environment. |
| Ingestion and validation | Receiving device events, checking structure and quality, and preparing data for downstream use. |
| Normalisation | Converting device-specific readings into consistent operational records that can be reported, analysed and routed. |
| Monitoring and workflows | Supporting dashboards, alerts, exports and service workflows for housing operations teams. |
| System integration | Passing selected data into existing organisational systems where appropriate, without forcing a separate operational silo. |

The implementation is designed to be device-aware without making the wider
operating model device-dependent. In practice, this means organisations can
combine different classes of connected equipment while still working from a
common reporting and monitoring layer.

---

## Capability Areas

HAPPYIoT is built around practical housing-sector use cases, including:

- Environmental and property condition monitoring
- Asset status and operational telemetry
- Digital alternatives for legacy connected services
- Metering, usage and estate-level reporting workflows
- Integration of existing IoT deployments into a single data path
- Exportable reporting for audit, review and operational follow-up
- Data analysis workflows that help teams identify patterns and exceptions

The exact device mix, site connectivity model and workflow design vary by
organisation. Those details are handled during discovery, survey, implementation
and ongoing support rather than published in this repository.

---

## Design Principles

HAPPYIoT is guided by a few practical technical principles:

- **Device flexibility**: support the most appropriate connected equipment for
  the use case, site and operational requirement.
- **Data consistency**: turn varied device readings into records that teams can
  understand, compare and report on.
- **Operational fit**: work alongside existing housing management, maintenance
  and compliance workflows where possible.
- **Managed delivery**: combine platform capability with survey, installation,
  integration, support and maintenance services.
- **Disclosure control**: keep public material useful without exposing customer
  data, security-sensitive architecture or implementation-specific details.

---

## Security and Data Handling

HAPPYIoT is operated as a managed service. Public documentation therefore avoids
implementation specifics, but the platform approach is based on standard
operational expectations for connected systems:

- Separation of public documentation from private implementation repositories
- No secrets, credentials or live configuration in public materials
- Customer and site information handled outside public repositories
- Access to operational data limited by role and business need
- Integration details shared only through appropriate project channels

Security researchers or partners should contact Social Telecoms CIC directly
rather than opening public issues that include sensitive information.

---

## Compliance Context

Housing providers are under increasing pressure to improve how they monitor,
evidence and respond to property and service conditions. HAPPYIoT is designed to
support operational readiness for areas such as:

- The PSTN switch-off and migration away from legacy connected services
- Awaab's Law and proactive property condition monitoring
- Heat network monitoring, metering and reporting requirements
- Broader audit, maintenance and asset-management workflows

This repository is not a legal or regulatory guide. It provides a technical
overview of how HAPPYIoT can support better data capture, reporting and
integration.

---

## Contact

For demos, implementation discussions or technical engagement:

| | |
| --- | --- |
| **Phone** | [01743 730100](tel:+441743730100) |
| **Email** | [enquiries@socialtelecoms.org.uk](mailto:enquiries@socialtelecoms.org.uk) |
| **Website** | [socialtelecoms.org.uk](https://www.socialtelecoms.org.uk) |
| **Address** | Vichy House, 264a Monkmoor Road, Shrewsbury, Shropshire SY2 5ST |

---

<p align="center">
  <sub>HAPPYIoT is developed and maintained by <a href="https://www.socialtelecoms.org.uk">Social Telecoms CIC</a>.</sub>
</p>
