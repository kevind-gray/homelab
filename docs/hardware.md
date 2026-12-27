# Server Hardware

## Overview

The initial homelab server is a repurposed Acer TravelMate P446-M laptop running Ubuntu Server. It currently provides the foundation for experimenting with Linux system administration, networking, self-hosted services, and cybersecurity.

The laptop is being used as a headless server, with administration performed remotely over SSH from my primary desktop computer. The homelab server is kept near the home router with its lid closed.

## Hardware Specifications

| Component | Specification |
|---|---|
| Manufacturer / Model | Acer TravelMate P446-M |
| Processor | Intel Core i5-5200U |
| CPU Configuration | 2 cores / 4 threads |
| Memory | 8 GB RAM |
| Storage | 500 GB HDD |
| Virtualization | Intel VT-x supported and enabled |
| Architecture | x86-64 |

## Operating System

| Component | Version |
|---|---|
| Operating System | Ubuntu Server 26.04.1 LTS |
| Kernel | Linux 7.0.0-44-generic |
| Architecture | x86-64 |

## Networking

The server currently connects to the local network through a USB Ethernet adapter, with its built-in Wi-Fi interface also enabled.

- **Primary administration connection:** USB Ethernet adapter
- **Connection type:** Wired Ethernet through USB
- **Address assignment:** DHCP
- **Wireless interface:** Intel Wireless 7265, connected and available as a secondary network interface

The onboard Ethernet connection is not being used because it was not functioning during setup.

Local network addressing and other private network details are intentionally excluded.

## Current Limitations and Considerations

The current hardware is suitable for learning, experimentation, and lightweight self-hosted services. However, its age and specifications impose some limitations.

- **Memory:** 8 GB of RAM limits the number and size of virtual machines we can comfortably run, as well as the number of services at once.
- **Processor:** The older dual-core processor is best suited to lightweight workloads.
- **Storage:** The existing HDD is slower than an SSD. Its initial SMART assessment passed, but its age and usage make regular monitoring and backups important.
- **Networking:** The current setup depends on a USB Ethernet adapter rather than the onboard Ethernet port.

These limitations will be considered when selecting my first services. Hardware upgrades or replacement may become appropriate as the project expands.

## Future Improvements

Potential hardware improvements include:

- Replacing the HDD with an SSD to improve system responsiveness.
- Increasing available memory.
- Establishing a dedicated server with more processing power and storage capacity.
- Expanding storage infrastructure to support personal file storage, backups, and media hosting.

These are longer-term considerations.

## Verification and Maintenance

Hardware health and system specifications will continue to be reviewed as the homelab develops. Initial inspections and ongoing maintenance considerations are documented below.


- HDD SMART health and overall drive condition.
- Available memory and storage utilization.
- Network adapter reliability.
- System temperatures and power stability.

This document will be updated as hardware is inspected, replaced, or expanded.

### HDD Health

The server's 500 GB Seagate Laptop HDD was inspected using `smartmontools`.

Initial SMART results:

- Overall SMART health assessment: PASSED
- Reallocated sectors: 0
- Current pending sectors: 0
- Offline uncorrectable sectors: 0
- Reported uncorrectable errors: 0
- Drive temperature during inspection: 34°C

A short SMART self-test completed without error.

The drive has approximately 16,540 reported power-on hours and 46,737 start-stop cycles. Its age and usage make regular monitoring and backups important, even though the initial health assessment did not indicate an immediate failure.

SMART monitoring does not replace a backup strategy.

### Battery Health and Power Management

The server contains an internal laptop battery and remains connected to AC power during normal operation.

Initial battery inspection reported:

- Current charge: 100%
- Battery status: Full
- Full-charge capacity: 2,872 mAh
- Original design capacity: 3,560 mAh
- Estimated capacity retention: 80.7%

These values are firmware-reported estimates.

### Charging Limit Investigation

The Acer-specific `acer_wmi` kernel driver is loaded, and the system exposes a WMI identifier used by the upstream Acer battery WMI driver.

However, the dedicated `acer-wmi-battery` module was not present in the running kernel's module directory when inspected.

No battery charging thresholds are currently configured through Linux.

Future work:
- Investigate upstream kernel support for `acer-wmi-battery`.
- Determine whether the laptop's firmware supports battery health mode.
- Consider an 80% charging limit if supported.
