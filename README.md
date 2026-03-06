namespaced-wireguardvpn
=======================

`namespaced-wireguardvpn` is a wrapper script for Wireguard on Linux that uses network namespaces to provide an isolated and secure VPN environment. It creates a dedicated network namespace where all traffic is routed through a Wireguard tunnel, protecting against deanonymization, route injection, and "Port Fail" attacks.

## Features

- **Wireguard Support**: Native integration with Wireguard for high-performance, secure tunneling.
- **Network Isolation**: Applications running in the `protected` namespace have no access to physical interfaces, preventing leaks.
- **Config Rotation**: Supports a folder of configurations (`--configs`) and will pick a random one on startup or failure.
- **Health Checks**: Periodically (every 15 minutes by default) pings `1.1.1.1` from within the namespace to ensure the connection is alive.
- **Automatic Reconnection**: If a health check fails, the script automatically picks a new configuration and reconnects.
- **Namespace Cleanup**: Gracefully removes the namespace and virtual interfaces on shutdown or restart.

## Usage

### Starting the VPN

```bash
# Start with a single configuration file:
sudo ./namespaced-wireguardvpn --config /path/to/vpn.conf

# Start with a directory of configuration files (picks one at random):
sudo ./namespaced-wireguardvpn --configs /etc/wireguard/configs/
```

### Running Applications in the Namespace

Once the VPN is running, you can execute any command or shell inside the isolated environment:

```bash
# Start an interactive shell
sudo ip netns exec protected sudo -u $USER -i

# Run a specific application (e.g., curl)
sudo ip netns exec protected curl https://ifconfig.me
```

For an actual example as to what I run you can have a look at my radarr.service file which I use to run radarr inside the namespace

### Host Connectivity

The script sets up a bridge (`br-vpn`) to allow communication between the host and the namespace:
- **Host IP**: `10.0.0.1`
- **Namespace IP**: `10.0.0.2`

If you run a web server inside the namespace, you can access it from the host at `http://10.0.0.2`. Conversely, an app in the namespace can reach the host at `10.0.0.1`.

## Installation as a Service

A systemd service file is provided as a guide.

1. Copy the script to `/usr/local/bin/namespaced-wireguardvpn`.
2. Copy `namespaced-wireguardvpn.service` to `/etc/systemd/system/`.
3. Edit the service file to point to your configuration directory.
4. Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now namespaced-wireguardvpn
```

## Requirements

- `wireguard-tools` (`wg` command)
- `iproute2` (`ip` command)
- Python 3.6+

## Security Benefits

- **No IPv6 Leaks**: The namespace is created without IPv6 connectivity to the physical network.
- **DNS Protection**: DNS is configured specifically for the namespace via `/etc/netns/protected/resolv.conf`, preventing leaks to local LAN resolvers.
- **Kill-switch by Design**: If the Wireguard interface goes down or is removed, processes in the namespace have no other path to the Internet.
