# AdGuard VPN Docker gateway

<img src="docs/media/adguard-vpn-docker-gateway.gif" width="100%" alt="A tour in 26 seconds. Containers use the tunnel of the gateway, the kill switch blocks them when the VPN drops, one line adds a container">

This sends any Docker container through AdGuard VPN. The official AdGuard VPN program runs in a small gateway container, and
your other containers use its network. They can only reach the internet through the tunnel.

If the VPN drops, their traffic is blocked instead of leaking over your normal connection. qBittorrent is included as an
example, and any other service works the same way.

## What it does

- **One way out.** Containers behind the gateway have no other path to the internet than the tunnel.
- **A kill switch.** It is set before anything connects and stays in place while the VPN is down.
- **It reconnects by itself.** The connection is checked every 30 seconds.
- **Your web interfaces stay reachable.** Answers to your home network do not go through the tunnel.

Images like gluetun cover many VPN providers, but as far as I know not AdGuard VPN. This repository fills that gap with plain
Debian, the official program and a few lines of shell.

## What you need

- Linux with Docker and Compose v2, for example a NAS, a server, a Raspberry Pi or a virtual machine. The host needs
  `/dev/net/tun`.
- An AdGuard VPN account.
- The address range of your home network, for example `192.168.1.0/24`.

## Let an AI agent do it

Open Claude Code, Codex, GitHub Copilot or a similar tool on the machine that runs Docker and paste this.

```
Read https://raw.githubusercontent.com/gittezla/adguard-vpn-docker-gateway/main/docs/setup-with-an-agent.md and set up the VPN gateway for me.
```

It asks for your home network, starts the gateway and checks that the traffic really uses the tunnel. You sign in to AdGuard yourself. If you prefer to do it by hand, follow the steps below.

## Step by step

### 1. Get the files

```bash
git clone https://github.com/gittezla/adguard-vpn-docker-gateway.git
cd adguard-vpn-docker-gateway
```

In `docker-compose.yaml` set `LAN_SUBNET` to your home network and `TZ` to your time zone. If you like, bind the published
port to the address of your server, for example `"192.168.1.10:8888:8888"`.

### 2. Start the gateway

```bash
docker compose up -d vpn
docker compose logs -f vpn
```

The first start installs the packages and the program. Then it reports that there is no connection, because you have not
signed in yet.

### 3. Sign in once

```bash
docker exec -it adguard-vpn adguardvpn-cli login
```

Open the link it prints in a browser and confirm with your AdGuard account. The login is kept in `./vpn-data`. The container
connects within 30 seconds, and the log shows the location.

### 4. Start the rest

```bash
docker compose up -d
```

### 5. Check that it works

```bash
docker exec -u 1000 qbittorrent curl -s https://ifconfig.me
docker exec adguard-vpn adguardvpn-cli status
```

The first command has to show the public address of the VPN, not yours.

## Add your own services

```yaml
  myservice:
    image: example/myservice:1.2.3
    network_mode: "service:vpn"
    depends_on:
      vpn:
        condition: service_healthy
    user: "1000:1000"          # never root, see below
```

- Publish its ports on the `vpn` service, not on the service itself. A container that uses the network of another one cannot
  publish ports.
- The service must not run as root. The kill switch lets root out through `eth0`, because the VPN program itself runs as
  root. For images from linuxserver.io that means a `PUID` other than `0`.

## Settings

These are environment variables of the `vpn` service in `docker-compose.yaml`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `LAN_SUBNET` | `192.168.1.0/24` | Your home network. Traffic to it does not use the tunnel, which the web interfaces need. |
| `VPN_LOCATION` | empty | Empty means the fastest server. Otherwise a location from `adguardvpn-cli list-locations`. |
| `CHECK_INTERVAL` | `30` | Seconds between two checks of the connection |
| `LOG_LIMIT_BYTES` | `5242880` | The files `app.log` and `tunnel.log` are emptied when they grow past this size. |

## How it works

```
LAN ──> host port 8888 ──> [ vpn container ] ── tun0 ──> AdGuard VPN ──> internet
                              │   eth0: only root (the VPN client) and LAN replies
                              │
                     shared network stack
                              │
                        [ qbittorrent ]   (network_mode: service:vpn, non-root)
```

1. The `vpn` container is a Debian 13 slim. On its first start it installs `iptables`, `iproute2`, `curl` and the AdGuard VPN
   program with the official install script.
2. Before anything connects, it sets the kill switch. Outgoing traffic on `eth0` is only allowed for root, for your home
   network and for the Docker network. Everything else has to leave through `tun0`. IPv6 is switched off.
3. It connects in TUN mode, checks the connection and reconnects if needed.
4. Services with `network_mode: "service:vpn"` use exactly this network. They do not run as root, so the kill switch applies
   to them.
5. Policy routes keep answers to your home network on `eth0`, while all internet traffic uses the tunnel.

## Things that cost me time

- **The login was lost after every new container.** The program ties its login to the device, which means `/etc/machine-id`
  or else the MAC address. A new container has neither. The script therefore keeps a machine ID in `./vpn-data` and copies it
  to `/etc/machine-id` on start, and the compose file sets a fixed `mac_address`. Keep both.
- **Restarting only the vpn container breaks the others.** They keep pointing to the old network. Restart the whole project
  with `docker compose down && docker compose up -d`.
- **A service does not start and the project shows an error.** The services wait until the VPN is healthy. If you are not
  signed in yet, they never start. Sign in and start the project again.
- **Growing logs.** The program writes to its logs on every status call. The script trims them.

## What it cannot do

- AdGuard VPN offers no incoming ports. Outgoing connections work, but other peers cannot connect to you.
- A service that runs as root is not protected by the kill switch.
- It works with AdGuard VPN only.

## State of the project

It has been running since October 2026 on a UGREEN NAS (UGOS Pro, x86_64) with AdGuard VPN CLI 1.7.12, Debian 13, iptables
1.8.11 (nf_tables) and qBittorrent 5.2.4. With the VPN connected, the public address seen from the qBittorrent user belonged
to a VPN data center. With the VPN disconnected, a request of that user was blocked and no DNS packets left through `eth0`.

The script here is the same as in that setup, with English messages and settings you can change. Its kill switch was checked
again in a throwaway container before publishing. If something does not work, please open an issue.

## Privacy and security

- The `vpn` container needs `NET_ADMIN` and `/dev/net/tun`. The services behind it need neither.
- The AdGuard VPN program comes from AdGuard's official install script on the first start. Review it or pin a version if that
  matters to you. The log shows which version was installed.
- `./vpn-data` holds your AdGuard VPN login. Do not share it. It is excluded in `.gitignore`.
- The gateway asks Quad9 (`9.9.9.9`, `149.112.112.112`) for names. While the tunnel is up, these questions go through it.

## License

[MIT](LICENSE). This project builds on the [AdGuard VPN CLI](https://github.com/AdguardTeam/AdGuardVPNCLI) and uses
[linuxserver/qbittorrent](https://github.com/linuxserver/docker-qbittorrent) as the example. It is not affiliated with or
endorsed by AdGuard.
