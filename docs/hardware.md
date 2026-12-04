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

The server currently connects to the local network through a USB Ethernet adapter.

- **Active network interface:** USB Ethernet adapter
- **Connection type:** Wired Ethernet through USB
- **Address assignment:** DHCP
- **Wireless interface:** Present, but not currently in use

The onboard Ethernet connection is not being used because it was not functioning during setup.

Local network addressing and other private network details are intentionally excluded.

## Current Limitations and Considerations

The current hardware is suitable for learning, experimentation, and lightweight self-hosted services. However, its age and specifications impose some limitations.

- **Memory:** 8 GB of RAM limits the number and size of virtual machines we can comfortably run, as well as the number of services at once.
- **Processor:** The older dual-core processor is best suited to lightweight workloads.
- **Storage:** The existing HDD is slower than an SSD and its health has not yet been assessed.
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

Hardware health and system specifications will continue to be reviewed as the homelab develops.

Items to investigate include:

- HDD SMART health and overall drive condition.
- Available memory and storage utilization.
- Network adapter reliability.
- System temperatures and power stability.

This document will be updated as hardware is inspected, replaced, or expanded.
