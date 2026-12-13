# Docker Ubuntu Manager

Spin up Ubuntu lab containers with Docker: SSH access, persistent data, an
OpenVPN server with client management, and an optional XFCE desktop with
Chrome through VNC or noVNC. Everything is driven by `make`.

## Features

- **Ubuntu servers** with SSH, started in one command.
- **Persistent data** kept in `./data`.
- **OpenVPN** server with client profiles you can apply to any container.
- **Network isolation** with a private and an external network for lab
  scenarios.
- **GUI mode**: XFCE desktop and Chrome, reachable over VNC or in the
  browser through noVNC.

## Demo

<table>
  <tr>
    <td align="center"><img src="docs/publics/login.png" alt="noVNC login"><br><sub>noVNC login</sub></td>
    <td align="center"><img src="docs/publics/xfce-desktop.png" alt="XFCE desktop"><br><sub>XFCE desktop</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/publics/chrome-browser.png" alt="Chrome browser"><br><sub>Chrome</sub></td>
    <td align="center"><img src="docs/publics/xcfe-terminal.png" alt="XFCE terminal"><br><sub>XFCE terminal</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/publics/ssh-access.png" alt="SSH access" width="50%"><br><sub>SSH access</sub></td>
  </tr>
</table>

## Getting Started

### Prerequisites

- Docker and Docker Compose.
- Basic knowledge of container networking.

Orbstack does not support isolated networks, so use standard Docker instead
([orbstack#1944](https://github.com/orbstack/orbstack/issues/1944)).

### Quick Start

```bash
git clone https://github.com/nolannguyen1212/uvm.git
cd uvm
make start gui=1
```

Then open <http://localhost:6080/vnc.html>.

## Usage

### Start and stop

| Mode | Command | Compose file |
| --- | --- | --- |
| Normal | `make start` | `deployments/ubuntu/server/docker-compose.yml` |
| VPN | `make start mode=vpn` | `deployments/vpn/docker-compose.yml` |
| GUI | `make start gui=1` | `deployments/ubuntu/gui/docker-compose.yml` |

`make stop` stops the current lab, and `make reset` removes all containers,
networks, volumes, and images.

### SSH

```bash
ssh root@localhost -p 2222
```

The password is `rootpassword`. Check the compose file if the port differs
when you run several containers.

### GUI mode

`make start gui=1` runs an Ubuntu server with SSH and XFCE4. You can reach
the desktop in three ways:

- **Browser (noVNC)**: <http://localhost:6080/vnc.html>
- **VNC client**: `localhost:5901`
- **SSH**: `ssh root@localhost -p 2222`

Inside the desktop, double-click **Google Chrome (Optimized)**, or run
`/root/start-chrome.sh`.

### Make commands

Run `make help` to list them.

| Command | Description |
| --- | --- |
| `make start` | Start the lab (normal, `mode=vpn`, or `gui=1`) |
| `make stop` | Stop the current lab |
| `make reset` | Remove containers, networks, volumes, and images |
| `make listconfigs` | List OpenVPN profiles on the server |
| `make apply-vpn-config SERVER=<name>` | Apply a VPN profile to a container |
| `make apply-push-routes` | Add a push route to the OpenVPN server |
| `make verify-vpn-config SERVER=<name>` | Check the VPN interface and routes in a container |

## OpenVPN

Start the lab in VPN mode first: `make start mode=vpn`.

### Apply a VPN profile to a container

```bash
make apply-vpn-config SERVER=<container_name>
```

This reads the profile ID from the OpenVPN server, copies `client.ovpn` to
`./data` and into the container, installs OpenVPN there, and starts the
client as a daemon.

### Push a route to clients

```bash
export PRIVATE_NETWORK_SUBNET=<subnet>
make apply-push-routes
```

This appends `push "route <subnet> 255.255.0.0"` to the OpenVPN server
configuration.

### Verify the connection

```bash
make verify-vpn-config SERVER=<container_name>
```

This prints `ip addr show tun0` and `ip route show` from inside the container.

## Notes

- `./data` holds the client configuration files; the Makefile creates it when needed.
- The OpenVPN container is named `openvpn` by default (`VPN_SERVER` in the
  `Makefile`).
- Check interfaces and firewall rules after changing network configuration.
