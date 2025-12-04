---
title: "Digital Ocean WireGuard Setup"
date: "Nov 23, 2025"
layout: post
---

## Create the droplet
1. Use the Docker marketplace image for easy setup.
2. SSH to the VM and update the OS
```bash
apt update
apt full-upgrade
```
3. Reboot.

## Configuration
- Follow the wg-easy container setup steps [here]({{ site.url }}/guides/wg-easy-docker-setup.html#container-setup). A routed setup is likely not appropriate in this environment.
- Insecure connections must be enabled until you set up a reverse proxy.

