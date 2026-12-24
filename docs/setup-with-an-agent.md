# Setting up the gateway with an AI agent

This page is written for AI agents that can run commands, such as Claude Code, Codex or GitHub Copilot. If you are a person, open
yours on the machine that runs Docker and paste this sentence.

```
Read https://raw.githubusercontent.com/gittezla/adguard-vpn-docker-gateway/main/docs/setup-with-an-agent.md and set up the VPN gateway for me.
```

If you would rather do it by hand, follow the [README](../README.md#step-by-step).

## For the agent

This project sends Docker containers through AdGuard VPN. Your job is to get the gateway running, let the user sign in, and prove
that traffic really leaves through the tunnel.

### Ground rules

- The user signs in to AdGuard in their own browser. Never ask for the password, and do not read or print anything in `vpn-data`.
- Only touch the folder of this project. Do not change other containers, the firewall or the router.
- Say what you are about to do before you start containers. If Docker is missing, tell the user how to install it and wait.
- Never weaken the kill switch in `vpn/entrypoint.sh` to make something work, and never let a service behind the VPN run as root.
- If something fails twice, stop and show the message instead of trying variations.

### 1. Find out what is there

```bash
docker compose version
ls -l /dev/net/tun
ip route
id
```

Compose has to be version 2, and `/dev/net/tun` has to exist. `ip route` shows the address range of the home network. Ask the user to
confirm it, and ask whether they want qBittorrent, another service, or only the gateway.

### 2. Get the files and fill in the settings

```bash
git clone https://github.com/gittezla/adguard-vpn-docker-gateway.git
cd adguard-vpn-docker-gateway
```

In `docker-compose.yaml` set `LAN_SUBNET`, `TZ` and, if the user wants a certain location, `VPN_LOCATION`. Bind the published port to
the address of the server in the home network. Check first that port 8888 is free. Keep `mac_address` as it is, because the login
depends on it.

If the user wants another service, replace `qbittorrent` as described in
[Add your own services](../README.md#add-your-own-services). Its ports belong on the `vpn` service, and it must not run as root.

### 3. Start the gateway and let the user sign in

```bash
docker compose up -d vpn
docker compose logs --tail 30 vpn
```

The log says that there is no connection yet, which is normal. Ask the user to run this in their own terminal and to confirm the link
it prints.

```bash
docker exec -it adguard-vpn adguardvpn-cli login
```

Wait about 30 seconds and look at the state. Go on only when it is connected.

```bash
docker exec adguard-vpn adguardvpn-cli status
```

### 4. Start the rest and check it

```bash
docker compose up -d
docker compose ps
docker exec -u 1000 qbittorrent curl -s https://ifconfig.me
curl -s https://ifconfig.me
```

The two addresses have to be different. If they are the same, stop the service behind the VPN and tell the user. With another service
than qBittorrent, use its name and a user that is not root.

### Before you finish

Tell the user the address of the web interface, the location of the VPN, and that `vpn-data` holds the login and must stay private.
Also tell them to restart the whole project and never only the `vpn` container. Mention anything you skipped or could not test.
