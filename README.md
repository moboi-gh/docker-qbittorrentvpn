# [qBittorrent](https://github.com/qbittorrent/qBittorrent), WireGuard and OpenVPN
[![Publish Docker image](https://github.com/moboi-gh/docker-qbittorrentvpn/actions/workflows/publish-image.yml/badge.svg)](https://github.com/moboi-gh/docker-qbittorrentvpn/actions/workflows/publish-image.yml)
[![Container image](https://img.shields.io/badge/ghcr.io-docker--qbittorrentvpn-blue)](https://github.com/moboi-gh/docker-qbittorrentvpn/pkgs/container/docker-qbittorrentvpn)

Docker container which runs [qBittorrent](https://github.com/qbittorrent/qBittorrent) 5.3.2 with libtorrent 1.2.20 while connecting to WireGuard or OpenVPN with an iptables killswitch to prevent IP leakage when the tunnel goes down. Images are available for `linux/amd64` and `linux/arm64`.

[preview]: https://raw.githubusercontent.com/DyonR/docker-templates/master/Screenshots/qbittorrentvpn/qbittorrentvpn-webui.png "qBittorrent WebUI"
![alt text][preview]

# Docker Features
* Base: Debian 13.8 slim
* [qBittorrent](https://github.com/qbittorrent/qBittorrent) 5.3.2 compiled from a checksum-verified release archive
* [libtorrent](https://github.com/arvidn/libtorrent) 1.2.20 compiled from source
* Native `linux/amd64` and `linux/arm64` builds
* Selectively enable or disable WireGuard or OpenVPN support
* IP tables killswitch to prevent IP leaking when VPN connection fails
* Configurable UID and GID for config files and /downloads for qBittorrent
* Created with [Unraid](https://unraid.net/) in mind
* BitTorrent port 8999 exposed by default

## Run container from GitHub Container Registry

Images are published publicly to [GHCR](https://github.com/moboi-gh/docker-qbittorrentvpn/pkgs/container/docker-qbittorrentvpn) and can be pulled without signing in. Use GHCR for current and future builds.

To run the container use this command, with additional parameters, please refer to the Variables, Volumes, and Ports section:

```
$ docker run  -d \
              -v /your/config/path/:/config \
              -v /your/downloads/path/:/downloads \
              -e "VPN_ENABLED=yes" \
              -e "VPN_TYPE=wireguard" \
              -e "LAN_NETWORK=192.168.0.0/24" \
              -p 8080:8080 \
              --cap-add NET_ADMIN \
              --sysctl "net.ipv4.conf.all.src_valid_mark=1" \
              --restart unless-stopped \
              ghcr.io/moboi-gh/docker-qbittorrentvpn:latest
```

## Docker Tags

| Tag | Description |
|----------|----------|
| `ghcr.io/moboi-gh/docker-qbittorrentvpn:latest` | Latest successful build from `master`, for amd64 and arm64 |
| `ghcr.io/moboi-gh/docker-qbittorrentvpn:sha-<full-commit-SHA>` | Build from a specific Git commit, for amd64 and arm64 |

Use a commit tag or image digest to pin a deployment. The workflow publishes
commit tags and `latest` only.

To build and publish manually, first authenticate to `ghcr.io` with package
write access, then run:

```sh
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag ghcr.io/moboi-gh/docker-qbittorrentvpn:latest \
  --push .
```

## Automatic builds on GitHub Container Registry

The `Publish Docker image` GitHub Actions workflow builds native `linux/amd64`
and `linux/arm64` images on every push to `master`. It can also be run manually
from the Actions tab on `master`. A local commit triggers it only after being
pushed to GitHub. Both builds must pass the qBittorrent version smoke test before
the combined image is tagged.

The workflow publishes `ghcr.io/moboi-gh/docker-qbittorrentvpn:latest` and
`ghcr.io/moboi-gh/docker-qbittorrentvpn:sha-<full-commit-SHA>`. It uses the
repository's `GITHUB_TOKEN` with `packages: write`; no personal access token or
Docker Hub credentials are needed. The image's source label links the package
to this repository.

This repository's GHCR package is already public. If you fork the repository,
the workflow publishes under `ghcr.io/<owner>/<repository>`. Enable Actions
in your fork and, after the first publication, set your package's visibility
to **Public** if you want anonymous pulls. If publishing to an existing
package, grant your repository Actions write access in that package's settings.

Pull the current image directly:

```sh
docker pull ghcr.io/moboi-gh/docker-qbittorrentvpn:latest
```

# Variables, Volumes, and Ports
## Environment Variables
| Variable | Required | Function | Example | Default |
|----------|----------|----------|----------|----------|
|`VPN_ENABLED`| Yes | Enable VPN (yes/no)?|`VPN_ENABLED=yes`|`yes`|
|`VPN_TYPE`| Yes | WireGuard or OpenVPN (wireguard/openvpn)?|`VPN_TYPE=wireguard`|`openvpn`|
|`VPN_USERNAME`| No | If username and password provided, configures ovpn file automatically |`VPN_USERNAME=ad8f64c02a2de`||
|`VPN_PASSWORD`| No | If username and password provided, configures ovpn file automatically |`VPN_PASSWORD=ac98df79ed7fb`||
|`LAN_NETWORK`| Yes (atleast one) | Comma delimited local Network's with CIDR notation |`LAN_NETWORK=192.168.0.0/24,10.10.0.0/24`||
|`LEGACY_IPTABLES`| No | Use `iptables (legacy)` instead of `iptables (nf_tables)` |`LEGACY_IPTABLES=yes`||
|`ENABLE_SSL`| No | Let the container handle SSL (yes/no)? |`ENABLE_SSL=yes`|`yes`|
|`NAME_SERVERS`| No | Comma delimited name servers |`NAME_SERVERS=1.1.1.1,1.0.0.1`|`1.1.1.1,1.0.0.1`|
|`PUID`| No | UID applied to /config files and /downloads |`PUID=99`|`99`|
|`PGID`| No | GID applied to /config files and /downloads  |`PGID=100`|`100`|
|`UMASK`| No | |`UMASK=002`|`002`|
|`HEALTH_CHECK_HOST`| No |This is the host or IP that the healthcheck script will use to check an active connection|`HEALTH_CHECK_HOST=one.one.one.one`|`one.one.one.one`|
|`HEALTH_CHECK_INTERVAL`| No |This is the time in seconds that the container waits to see if the internet connection still works (check if VPN died)|`HEALTH_CHECK_INTERVAL=300`|`300`|
|`HEALTH_CHECK_SILENT`| No |Set to `1` to supress the 'Network is up' message. Defaults to `1` if unset.|`HEALTH_CHECK_SILENT=1`|`1`|
|`HEALTH_CHECK_AMOUNT`| No |The amount of pings that get send when checking for connection.|`HEALTH_CHECK_AMOUNT=10`|`1`|
|`RESTART_CONTAINER`| No |Set to `no` to **disable** the automatic restart when the network is possibly down.|`RESTART_CONTAINER=yes`|`yes`|
|`INSTALL_PYTHON3`| No |Set this to `yes` to install Python 3.13 for qBittorrent search plugins.|`INSTALL_PYTHON3=yes`|`no`|
|`ADDITIONAL_PORTS`| No |Adding a comma delimited list of ports will allow these ports via the iptables script.|`ADDITIONAL_PORTS=1234,8112`||

## Volumes
| Volume | Required | Function | Example |
|----------|----------|----------|----------|
| `config` | Yes | qBittorrent, WireGuard and OpenVPN config files | `/your/config/path/:/config`|
| `downloads` | No | Default downloads path for saving downloads | `/your/downloads/path/:/downloads`|

## Ports
| Port | Proto | Required | Function | Example |
|----------|----------|----------|----------|----------|
| `8080` | TCP | Yes | qBittorrent WebUI | `8080:8080`|
| `8999` | TCP | Yes | qBittorrent TCP Listening Port | `8999:8999`|
| `8999` | UDP | Yes | qBittorrent UDP Listening Port | `8999:8999/udp`|

# Access the WebUI
Access https://IPADDRESS:PORT from a browser on the same network. (for example: https://192.168.0.90:8080)

## Initial Credentials

The initial username is `admin`. On a fresh profile qBittorrent generates a temporary password and prints it in `docker logs`; sign in with that password and set a permanent one immediately. The historical `adminadmin` password is no longer accepted.

# How to use WireGuard 
The container will fail to boot if `VPN_ENABLED` is set and there is no valid .conf file present in the /config/wireguard directory. Drop a .conf file from your VPN provider into /config/wireguard and start the container again. The file must have the name `wg0.conf`, or it will fail to start.

## WireGuard IPv6 issues
If you use WireGuard and also have IPv6 enabled, it is necessary to add the IPv6 range to the `LAN_NETWORK` environment variable.  
Additionally the parameter `--sysctl net.ipv6.conf.all.disable_ipv6=0` also must be added to the `docker run` command, or to the "Extra Parameters" in Unraid.  
The full Unraid `Extra Parameters` would be: `--restart unless-stopped --sysctl net.ipv6.conf.all.disable_ipv6=0"`  
If you do not do this, the container will keep on stopping with the error `RTNETLINK answers permission denied`.
Since I do not have IPv6, I am did not test.
Thanks to [mchangrh](https://github.com/mchangrh) / [Issue #49](https://github.com/DyonR/docker-qbittorrentvpn/issues/49)  

# How to use OpenVPN
The container will fail to boot if `VPN_ENABLED` is set and there is no valid .ovpn file present in the /config/openvpn directory. Drop a .ovpn file from your VPN provider into /config/openvpn (if necessary with additional files like certificates) and start the container again. You may need to edit the ovpn configuration file to load your VPN credentials from a file by setting `auth-user-pass`.

**Note:** The script will use the first ovpn file it finds in the /config/openvpn directory. Adding multiple ovpn files will not start multiple VPN connections.

## Example auth-user-pass option for .ovpn files
`auth-user-pass credentials.conf`

## Example credentials.conf
```
username
password
```

## PUID/PGID
User ID (PUID) and Group ID (PGID) can be found by issuing the following command for the user you want to run the container as:

```
id <username>
```

# Issues
If you are having issues with this container please submit an issue on GitHub.  
Please provide logs, Docker version and other information that can simplify reproducing the issue.  
If possible, always use the most up to date version of Docker, you operating system, kernel and the container itself. Support is always a best-effort basis.

### Credits:
[MarkusMcNugen/docker-qBittorrentvpn](https://github.com/MarkusMcNugen/docker-qBittorrentvpn)  
[DyonR/jackettvpn](https://github.com/DyonR/jackettvpn)  
This projects originates from MarkusMcNugen/docker-qBittorrentvpn, but forking was not possible since DyonR/jackettvpn uses the fork already.
