
# Remote Access

## Overview

Tailscale provides secure remote access to the homelab without requiring services to be exposed directly to the public internet.

It creates a private network (tailnet) connecting authorized devices. This allows the server to be administered remotely using SSH, even when the client is outside the home network.

## Current Setup

The following devices are connected to the tailnet:

- **acer-server:** Ubuntu Server; hosts the homelab.
- **Fedora workstation:** Primary administration and development machine.
- **Samsung Android phone:** Mobile access and connectivity monitoring.

Tailscale runs on all three devices.

## Remote SSH Access

The server continues to use OpenSSH for remote administration. Tailscale provides the private network connection over which SSH traffic travels.

From an authorized device with Tailscale connected:

```bash
ssh kgray@<server-tailscale-ip>
```

The server's Tailscale IP can be found using:

```bash
tailscale ip -4
```

To check connected devices:

```bash
tailscale status
```

SSH authentication uses the server's existing user account. The first connection to a new address requires verification of the server's SSH host key fingerprint.

## Network Design and Security

- No router port forwarding is required.
- SSH is not intentionally exposed directly to the public internet.
- Tailscale provides encrypted connectivity between devices.
- OpenSSH remains responsible for server authentication and shell access.
- Only authorized devices connected to the tailnet should be used for administration.
- Private keys, passwords, authentication credentials, and account recovery information must never be committed to this repository.

Tailscale and SSH serve different purposes: Tailscale establishes private network connectivity, while SSH provides remote command-line access.

## Maintenance and Troubleshooting

Check whether Tailscale is running:

```bash
sudo systemctl status tailscaled
```

Check connected devices:

```bash
tailscale status
```

Check the server's Tailscale IPv4 address:

```bash
tailscale ip -4
```

If SSH fails, verify that:

1. The server is powered on and connected to the network.
2. Tailscale is running on both devices.
3. Both devices appear in the same tailnet.
4. The SSH service is running on the server.
5. The correct Tailscale IP and username are being used.

## Official Documentation

- [Tailscale Linux Installation](https://tailscale.com/docs/install/linux)
- [Tailscale Android Installation](https://tailscale.com/kb/1022/install-android)
- [Tailscale SSH and OpenSSH](https://tailscale.com/docs/features/ssh)
