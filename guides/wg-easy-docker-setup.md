---
title: "wg-easy Docker Setup"
date: "Nov 17, 2025"
layout: post
---

## Introduction
[`wg-easy`](https://github.com/wg-easy/wg-easy/) is a simple WireGuard client manager web UI. As a Docker service, all configuration is isolated from the host's WireGuard config and keys, so if you are migrating from a host native setup, your config will need to be re-created. Note that wg-easy expects to manage the `wg0` interface, so if you wish to run both, the host must use a different interface name. The [wiki](https://wg-easy.github.io/wg-easy/edge/examples/tutorials/basic-installation/) has additional guides and info for extending the setup with reverse proxy configuration and more.

## Docker Install
Follow the Docker install steps for your OS. Directions here will be for Artix.
1. Install the required packages, including the service for your init. \
   `doas pacman -Sy docker{,-compose,-s6}`.
2. Start the daemon: \
   `doas s6-rc -u change docker`.
3. Enable startup on boot: \
   `doas touch /etc/s6/adminsv/default/contents.d/docker && doas s6-db-reload`
4. Add your user to the docker group (sign out and back in to apply): \
   `doas usermod -aG docker $USER`

## Container setup
1. Create the compose file
```bash
doas mkdir -p /etc/docker/containers/wg-easy
doas chgrp -R docker /etc/docker
doas chmod -R 775 /etc/docker
cd /etc/docker/containers/wg-easy
curl -o docker-compose.yml https://raw.githubusercontent.com/wg-easy/wg-easy/master/docker-compose.yml
```
2. Container configuration
	- If the web UI will only be exposed on the local network, uncomment `environment` and `INSECURE`.
	- For a routed config (clients are not NATed by the WG server)
		1. Remove any `ports:`, `sysctls:`, and `network:` sections.
		2. Change `network_mode` to `host`.
		3. Add the network device to the `wg-easy` service. \
		   `devices: [/dev/net/tun:/dev/net/tun]`
		4. Set the required sysctls in `/etc/sysctl.d/90-wireguard.conf`
```ini
net.ipv4.ip_forward=1
net.ipv4.conf.all.src_valid_mark=1
net.ipv6.conf.all.disable_ipv6=0
net.ipv6.conf.all.forwarding=1
net.ipv6.conf.default.forwarding=1
```
		   `sysctl -p /etc/sysctl.d/90-wireguard.conf`
	- Start the container: `docker compose up -d`.
3. Configure wg-easy
	1. Navigate to `http://host.tld:51821`
	2. Follow the setup wizard to create an admin account and set client config options. Note that this port is the external WAN port, not the WG interface port.
	3. Admin Panel Config
		- Config: client profile defaults
		- Interface: WG service config
		- Hooks: iptables routing rules
			- Remove the IPv4 and v6 MASQUERADE rules from `postUp` and `postDown` for a routed config. Don't forget to restart the interface.
	4. Account config
		- optionally enable TOTP
	4. Add users!

## Network Configuration
- Add a port mapping on the router to expose the local WG port.
- For a routed config, add a static route for the WG subnet. By default, wg-easy uses `10.8.0.0/24` and `fdcc:ad94:bacf:61a4::cafe:0/112`.

