# uvm

Disposable Ubuntu lab containers for testing SSH access, OpenVPN routing, and
a remote desktop. One `make` command brings up an Ubuntu server, an Ubuntu
server behind an OpenVPN gateway, or an XFCE desktop with Chrome you can open
in the browser.

## Features

- **Three modes**: a plain Ubuntu server, a VPN lab, or a GUI desktop.
- **VPN lab**: an OpenVPN server between a private and an external network,
  with `make` targets to apply a client profile, push a route, and verify it.
- **GUI desktop**: XFCE and Chrome over VNC or noVNC.
- **Local only**: published ports bind to `127.0.0.1`.
- **Bounded**: each container is limited to 4 GB of memory and 2 CPUs.

## Demo

<table>
  <tr>
    <td align="center"><img src="docs/publics/login.png" alt="noVNC login"><br><sub>noVNC login</sub></td>
    <td align="center"><img src="docs/publics/xfce-desktop.png" alt="XFCE desktop"><br><sub>XFCE desktop</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/publics/chrome-browser.png" alt="Chrome browser"><br><sub>Chrome</sub></td>
    <td align="center"><img src="docs/publics/ssh-access.png" alt="SSH access"><br><sub>SSH access</sub></td>
  </tr>
</table>

## Getting Started

### Prerequisites

- Docker with Docker Compose v2 (`docker compose`).
- Standard Docker rather than Orbstack, which does not support the isolated
  networks the VPN lab needs ([orbstack#1944](https://github.com/orbstack/orbstack/issues/1944)).

### Quick Start

```bash
git clone https://github.com/nolannguyen1212/uvm.git
cd uvm
make start gui=1
```

Then open <http://localhost:6080/vnc.html>.

## Usage

| Command | Description |
| --- | --- |
| `make start` | Start an Ubuntu server with SSH |
| `make start mode=vpn` | Start the VPN lab |
| `make start gui=1` | Start a server with an XFCE desktop and Chrome |
| `make stop` | Stop the current lab |
| `make reset` | Remove this project's containers, networks, volumes, and images |
| `make listconfigs` | List OpenVPN profiles on the server |
| `make apply-vpn-config SERVER=<name>` | Apply a VPN profile to a container |
| `make apply-push-routes` | Add a push route to the OpenVPN server |
| `make verify-vpn-config SERVER=<name>` | Check the VPN interface and routes in a container |

Run `make help` for the same list. Compose files live in
`deployments/ubuntu/server`, `deployments/ubuntu/gui`, and `deployments/vpn`.

### SSH

```bash
ssh root@localhost -p 2222
```

### GUI

`make start gui=1` runs XFCE4 with SSH and a VNC server. Connect through any
of these:

- **Browser (noVNC)**: <http://localhost:6080/vnc.html>
- **VNC client**: `localhost:5901`
- **SSH**: `ssh root@localhost -p 2222`

In the desktop, double-click **Google Chrome (Optimized)** or run
`/root/start-chrome.sh`.

### VPN lab

`make start mode=vpn` starts `openvpn` on both networks, `private-ubuntu` on
the private network, and `external-ubuntu` on the external network with
`NET_ADMIN` and `/dev/net/tun`. A typical run connects `external-ubuntu`
to the private network:

```bash
make start mode=vpn
make apply-push-routes
make apply-vpn-config SERVER=external-ubuntu
make verify-vpn-config SERVER=external-ubuntu
```

- `apply-push-routes` appends `push "route <subnet> 255.255.0.0"` to the
  server configuration if it is not there yet. The subnet is
  `PRIVATE_NETWORK_SUBNET`, which defaults to `172.20.0.0`.
- `apply-vpn-config` copies the client profile to `./data/client.ovpn` and
  into the container, installs OpenVPN there, and starts the client as a
  daemon.
- `verify-vpn-config` prints `ip addr show tun0` and `ip route show` from
  inside the container.

### Configuration

Override these environment variables before `make start`:

| Variable | Default |
| --- | --- |
| `SSH_NETWORK_SUBNET` | `172.20.0.0` (`/16`, normal and GUI modes) |
| `PRIVATE_NETWORK_SUBNET` | `172.20.0.0` (`/16`, VPN mode) |
| `EXTERNAL_NETWORK_SUBNET` | `194.147.100.0` (`/24`, VPN mode) |
| `PRIVATE_OPENVPN_IP` / `PUBLIC_OPENVPN_IP` | `172.20.0.112` / `194.147.100.112` |
| `PRIVATE_UBUNTU_IP` / `EXTERNAL_UBUNTU_IP` | `172.20.0.100` / `194.147.100.100` |

## Security

uvm is a local lab, not a hardened environment. The images ship with fixed
passwords (`root` / `rootpassword`, `ubuntu` / `mysecretpassword`) and allow
root SSH login with a password. Published ports bind to `127.0.0.1`; keep it
that way, and do not expose the containers to an untrusted network.
