<div align="center">

<img src="snap/gui/beszel.png" alt="Beszel logo" width="128" />

# Beszel

**Monitor servers and containers from one lightweight web dashboard.**

[![beszel](https://snapcraft.io/beszel/badge.svg)](https://snapcraft.io/beszel)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Beszel](https://github.com/henrygd/beszel), a server monitoring hub and agent with historical data, Docker statistics and alerts.

</div>

---

## Getting Started

<a href="https://snapcraft.io/beszel"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install beszel
```

The hub starts on [http://127.0.0.1:8090](http://127.0.0.1:8090). Create your account there before you open the hub to a network: until then, anyone who reaches it can create the first account.

The agent is installed disabled. To monitor this machine, choose **Add System** in the hub, copy the public key, then run:

```bash
sudo snap set beszel agent-key='ssh-ed25519 AAAA...'
sudo snap connect beszel:system-observe
sudo snap connect beszel:hardware-observe
sudo snap connect beszel:mount-observe
sudo snap connect beszel:network-observe
sudo snap start --enable beszel.agent
```

Add the system with host `127.0.0.1` and port `45876`. On a classic system, container statistics need Docker Engine and `sudo snap connect beszel:docker`. This optional connection grants privileged access to the Docker daemon.

## Configure

| Setting | Accepted values | Default |
| --- | --- | --- |
| `hub-address` | `host:port`, `[IPv6]:port` or `:port` | `127.0.0.1:8090` |
| `agent-listen` | Port, `host:port`, `[IPv6]:port` or a socket under `/var/snap/beszel/common` | `127.0.0.1:45876` |
| `agent-key` | Public key or keys of the hub | Unset |
| `agent-hub-url` | `http://` or `https://` address of the hub | Unset |

```bash
sudo snap set beszel agent-listen=45876
```

Changes restart the services. A hub on another machine needs `agent-listen` on a reachable address. To have the agent connect out instead, set `agent-hub-url` and use `sudoedit /var/snap/beszel/common/agent.env` to add a `TOKEN=` line with the token from the hub. This file is readable only by root. Restart the agent after editing it.

Other [upstream environment variables](https://beszel.dev/guide/environment-variables) go in `/var/snap/beszel/common/hub.env` or `agent.env`, one `NAME=value` per line; restart the service after editing. The settings above take precedence.

To run only the agent, disable the hub with `sudo snap stop --disable beszel.hub`.

The hub keeps its data in `/var/snap/beszel/common/beszel_data`. Use `sudo beszel superuser upsert` to reset an administrator password.

## Limitations

- The agent uses `/var/lib/snapd/hostfs` to find the host filesystem. Access is limited by the connected interfaces. List other disks in `EXTRA_FILESYSTEMS` by device name.
- NVIDIA GPU statistics, S.M.A.R.T. data and pending package updates are not collected: `nvidia-smi`, `smartctl` and the host package manager are not available in the sandbox.
- The agent can list systemd services with `system-observe`. Host journal logs are outside its access.
- Podman containers cannot be monitored.
- `snap revert` does not roll back the hub database. Back up before upgrading.

## Build

```bash
git clone https://github.com/sidalit/beszel-snap.git
cd beszel-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/beszel-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/henrygd/beszel/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/beszel-snap/blob/main/LICENSE).
