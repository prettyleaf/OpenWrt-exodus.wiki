# Wiki

## OpenWrt

### Release

Push a tag `vMAJOR.MINOR.PATCH` (for example `v1.27.0`). The `release-packages` workflow writes the version of the tag into `exodus` and `luci-app-exodus`, builds the packages for every supported architecture and attaches `exodus_<arch>-<branch>.tar.gz` to the GitHub release, which is what the installer downloads. A tag of another form fails the release.

#### Versions

Exodus has one version for all routers, the version of the release:

| Router | Where the version is |
| --- | --- |
| OpenWrt | the tag: `v1.27.0` builds `exodus` and `luci-app-exodus` 1.27.0-r1; `PKG_VERSION` in their Makefiles is for local builds |
| Keenetic / Netcraze | `keenetic/opt/share/exodus/VERSION` of the `keenetic` branch |
| Asus / Asuswrt-Merlin | `asuswrt/opt/share/exodus/VERSION` of the `asuswrt` branch |

The Keenetic and Asuswrt-Merlin branches are installed from the branch itself, their version is raised together with their code; CI checks that it is `MAJOR.MINOR.PATCH`. Their update page offers an update when the code of the branch changes. `mihomo-meta` has the version of the Mihomo core it packages.

Before 1.27.0 `exodus` had versions by date (`2026.04.08`), they are higher than 1.27.0 for the package managers: the installer installs the packages of the release with `opkg install --force-downgrade`, `apk add` installs the given files as they are.

The Mihomo core is not compiled: `mihomo-meta` downloads the official binary for the target architecture and checks its sha256. The `dependabot` workflow checks MetaCubeX releases daily and opens a pull request that bumps the version and the hashes in `mihomo-meta/Makefile`.

### Install & Update

Prebuilt packages are published for OpenWrt 24.10, 25.12 and SNAPSHOT on these architectures: `x86_64`, `aarch64_cortex-a53`, `aarch64_generic`, `aarch64_cortex-a72`, `aarch64_cortex-a76`, `mipsel_24kc`, `arm_cortex-a7_neon-vfpv4` (see `DISTRIB_ARCH` in `/etc/openwrt_release`). For other architectures build the packages from source, see [Compilation](#compilation).

Packages are downloaded directly from [GitHub Releases](https://github.com/prettyleaf/openwrt-exodus/releases) for the architecture and OpenWrt version of the router, then installed locally. Dependencies are installed from the official OpenWrt feeds. Run the same command again to update.

The packages are `exodus`, `luci-app-exodus` and `luci-i18n-exodus-*`. If `nikki` / `luci-app-nikki` are installed, the installer replaces them and keeps the config, profiles and subscriptions (they are shared, the config stays at `/etc/config/nikki`).

```shell
wget -O - https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/main/install.sh | ash
```

The installer first checks that the router can download from GitHub, then asks which [core](#core) to install. Settings for a run are passed as environment variables before `ash`:

| Variable | |
| --- | --- |
| `VERSION=v1.26.1` | install a specific release instead of the latest one |
| `CORE=meta`, `CORE=alpha`, `CORE=prizrak` | install this [core](#core) without asking |
| `GH_PROXY=https://example.com/ghproxy/TOKEN` | download from GitHub through [gh-proxy](#if-github-is-blocked), `GH_PROXY=` goes back to direct downloads |
| `LOW_SPACE=1` | remove the current core before installing the new one, for routers with little free flash |

```shell
wget -O - https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/main/install.sh | VERSION=v1.26.1 CORE=alpha ash
```

Installed packages can also be updated from LuCI: `Services → Exodus → Update`. It runs the same installer with the core and the gh-proxy chosen last time. On routers with little free flash enable the low flash space mode there, it removes the current core before installing the new one.

#### If GitHub is blocked

When the router can not download from GitHub, the installer checks [jsDelivr](https://www.jsdelivr.com/): if it is reachable, GitHub is blocked by the provider, if it is not, the router probably has no internet or DNS. jsDelivr mirrors files of the repository, but not release files, so the packages and the cores can only come from GitHub. Deploy [gh-proxy](https://github.com/prettyleaf/gh-proxy) on a server that can reach GitHub and install through it. Its address with the token looks like `https://example.com/ghproxy/TOKEN`.

In a terminal the installer asks for the gh-proxy address itself. It can also be given in advance, together with downloading the installer through the same gh-proxy or from jsDelivr:

```shell
# through gh-proxy
wget -O - https://example.com/ghproxy/TOKEN/https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/main/install.sh | GH_PROXY=https://example.com/ghproxy/TOKEN ash
# the installer from jsDelivr, it may lag behind the repository by a few hours
wget -O - https://cdn.jsdelivr.net/gh/prettyleaf/openwrt-exodus@main/install.sh | GH_PROXY=https://example.com/ghproxy/TOKEN ash
```

The address is saved in `/etc/config/nikki`, the next runs and the update page download through it. When the saved gh-proxy does not work, the installer tries to download directly. Run the installer with `GH_PROXY=` to forget it. If `GHP_ALLOW_LIST` of the gh-proxy is set, allow `prettyleaf/openwrt-exodus` in it, and also `MetaCubeX/mihomo` and `legiz-ru/Prizrak-Core` for the Alpha and Prizrak-Core cores.

Without gh-proxy, download `exodus_<arch>-<branch>.tar.gz` for your router from the releases page on another machine, copy it to `/tmp` on the router and install the packages from it (only the Mihomo Meta core):

```shell
# <arch> is DISTRIB_ARCH from /etc/openwrt_release, <branch> is openwrt-24.10, openwrt-25.12 or SNAPSHOT
# if nikki is installed, remove it first (the config is kept): opkg remove luci-app-nikki nikki / apk del luci-app-nikki nikki
mkdir -p /tmp/exodus && tar -x -z -f /tmp/exodus_<arch>-<branch>.tar.gz -C /tmp/exodus
# for opkg (OpenWrt 24.10), --force-downgrade replaces exodus versioned by date (2026.04.08) or a newer release
opkg update && opkg install --force-downgrade /tmp/exodus/mihomo-meta_*.ipk /tmp/exodus/exodus_*.ipk /tmp/exodus/luci-app-exodus_*.ipk
# for apk (OpenWrt 25.12 and SNAPSHOT)
apk update && apk add --allow-untrusted /tmp/exodus/mihomo-meta-[0-9]*.apk /tmp/exodus/exodus-[0-9]*.apk /tmp/exodus/luci-app-exodus-[0-9]*.apk
```

### Migrating from Nikki

Exodus is a fork of Nikki and takes its settings as they are, the migration is the install:

1. Run the installer from [Install & Update](#install--update). It removes `nikki`, `luci-app-nikki`, `luci-i18n-nikki-*` and the feed of Nikki, then installs Exodus in their place.
2. The settings in `/etc/config/nikki`, the mixin file, profiles and subscriptions in `/etc/nikki` are kept, the service starts with them. It is still `/etc/init.d/nikki`.
3. The pages move from `Services → Nikki` to `Services → Exodus`. Check the subscription and the devices on `App Config`: HWID headers are sent by default, they are turned off on `Profile` for a subscription that does not need them.

Going back: remove the packages with the package manager (`opkg remove luci-app-exodus exodus` or `apk del luci-app-exodus exodus`) and install Nikki by its instructions, the settings stay. `uninstall.sh` removes the settings too.

### Core

The installer asks which core to install when it runs in a terminal, `CORE=` chooses it without asking. Press Enter to keep the current one.

| Core | `CORE` | |
| --- | --- | --- |
| Mihomo Meta | `meta` | the latest stable release of [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo/releases), packaged as `mihomo-meta` and verified by sha256, the default |
| Mihomo Alpha | `alpha` | the latest development build of MetaCubeX/mihomo, [Prerelease-Alpha](https://github.com/MetaCubeX/mihomo/releases/tag/Prerelease-Alpha) |
| Prizrak-Core | `prizrak` | the latest release of [legiz-ru/Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core/releases), a fork of mihomo |

Alpha and Prizrak-Core are downloaded from their GitHub releases for the architecture of the router and replace the binary of `mihomo-meta`, the package itself stays installed as a dependency. The chosen core is saved in `/etc/config/nikki`: the next runs of the installer and the update page update it to the latest build. Choosing Mihomo Meta again brings back the stable core of the installed `mihomo-meta` version.

## Keenetic / Netcraze

### Requirements

- KeeneticOS 4.x or newer with the **OPKG** and **Netfilter subsystem kernel modules** components, and the IPv6 component for IPv6.
- [Entware](https://help.keenetic.com/hc/en-us/articles/360021214160) installed (USB drive or internal storage) and about 70 MB free: the Mihomo core is about 40 MB, yq about 15 MB.
- Architectures: `aarch64` (arm64), `mipsel` and `mips` (softfloat).
- XKeen must be stopped and removed from autostart, both intercept the traffic.

| Component | Why |
| --- | --- |
| **Open Package support** (OPKG) | required, Entware runs on it |
| **Kernel modules for Netfilter** | required: TPROXY (UDP, and TCP in the TPROXY mode) and the DSCP marks |
| **IPv6 protocol** | for IPv6 through the proxy, always on in KeeneticOS 5 |
| USB drives and the **Ext** file system | when Entware is on a USB drive |

### Install & Update

In the SSH console of Entware:

```shell
opkg update && opkg install curl
curl -fsSL https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/keenetic/install.sh | sh
```

The installer installs Entware packages (`curl jq ipset iptables ip-full lighttpd lighttpd-mod-cgi ca-bundle`), checks access to GitHub, asks for the [core](#core) and the password of the web UI, downloads Mihomo and yq. At the end it prints the address of the web UI, `http://192.168.1.1:9099/` by default.

Options are passed as environment variables before `sh`:

```shell
curl -fsSL https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/keenetic/install.sh | CORE=alpha PASSWORD=secret sh
```

| Variable | Value |
| --- | --- |
| `CORE` | `meta` (stable Mihomo), `alpha` (Mihomo Alpha) or `prizrak` ([Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core)) |
| `GH_PROXY` | address of [gh-proxy](https://github.com/prettyleaf/gh-proxy) with the token when the provider blocks GitHub, e.g. `https://example.com/ghproxy/TOKEN` |
| `PASSWORD` | password of the web UI on the first install, otherwise it is asked or generated |
| `LOW_SPACE=1` | remove the current core before downloading the new one when there is not enough space |
| `REF` | a branch or a tag instead of `keenetic` |

Only `curl` is needed to start the installer, it installs the others itself. They can be installed beforehand, for example when `opkg` fails inside the installer:

```shell
opkg update
opkg install curl ca-bundle jq ipset iptables ip-full lighttpd lighttpd-mod-cgi
```

| Package | Why |
| --- | --- |
| `curl` | downloads: the installer, subscriptions, updates; requests to the router |
| `ca-bundle` | certificates for HTTPS |
| `jq` | settings and the API of the web UI, the plain `jq` is enough |
| `ipset` | sets of devices and networks in the rules |
| `iptables` | the proxy rules, `ip6tables` is a part of it |
| `ip-full` | the route and the rule of TPROXY |
| `lighttpd`, `lighttpd-mod-cgi` | the web UI |

The Mihomo core and yq are not Entware packages: the installer downloads them from GitHub into `/opt/libexec/exodus`.

### Migrating from XKeen

Exodus replaces XKeen with the Mihomo core, both intercept the same traffic and can not run together.

1. Stop XKeen and turn off its autostart (`xkeen -stop`, `xkeen -auto off`), or remove it completely (`xkeen -remove`). The installer of Exodus stops with an error while XKeen is running.
2. Install Exodus, see [Install & Update](#install--update-1).
3. **Profiles**: add the subscription of your provider, the same link as in `proxy-providers` of XKeen. Or take the whole config of XKeen as a profile and choose `File: xkeen.yaml` on **Status**:

   ```shell
   cp /opt/etc/mihomo/config.yaml /opt/etc/exodus/profiles/xkeen.yaml
   ```

   Exodus sets its ports, the DNS listener, the API and the dashboard over the profile, TUN of the profile is turned off.
4. **Status → Devices**: XKeen proxies the devices of the `XKeen` access policy, Exodus chooses them here. To proxy only them, choose the mode **Only selected** and these devices or their segment. The policy can be removed in the router afterwards.
5. **Settings**: the DSCP marks 61, 62 and 63 are the same as in XKeen. The ports of `port_proxying.lst` and `port_exclude.lst` and the networks of `ip_exclude.lst` from `/opt/etc/xkeen` go to **Ports and exclusions**.

Going back to XKeen: turn off **Enable** on **Status** or [uninstall](#uninstall) Exodus, then `xkeen -auto on` and `xkeen -start`.

### How To Use

1. Open `http://<router address>:9099/` and log in. The web UI is in English and Russian, with light and dark themes.
2. **Profiles**: add a subscription or upload a profile. HWID headers for panels with a device limit (Remnawave) are sent by default, their values are shown on the same page.
3. **Status**: enable the service, choose the profile, choose the mode and the devices / Wi-Fi points / segments in the Devices section, then **Save & Apply**.
4. **Settings** holds only what makes sense to change on Keenetic: proxy modes, ports and exclusions, DSCP, a few Mihomo options, your own rules, the service. Everything else (DNS servers, hosts, sniffer, rule providers) goes to the profile or to the mixin file on the **Editor** page, it is merged into the profile on every start.

The **Dashboard** button opens Zashboard, the core downloads it on the first start.

#### Wi-Fi Points and Devices

Names of devices, Wi-Fi access points and parental control are read from RCI of the router at `127.0.0.1:79`, requests from the router itself need no token. The firmware version and the model for the HWID headers come from there too, or from `ndmc` when RCI does not answer. If the router does not give the list, only the neighbours of the router from its ARP table are shown.

- **Segment** (Home network, Guest network and so on): all its devices.
- **Wi-Fi point**: the devices connected to it at the moment. The list is synced with the router every 30 seconds.
- **Device**: by MAC, with IPv4 and IPv6. The IP of a known device is saved as its MAC.

DNS follows the choice: proxied devices ask Mihomo, the others ask the router.

#### DSCP / QoS

The marks are set by the devices. On Windows, with QoS policies: `gpedit.msc` → Policy-based QoS → Create new policy with the DSCP value for the application. On a Windows outside of a domain set this in the registry first:

```
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\QoS]
"Do not use NLA"="1"
```

and reboot. The marks are changed on Settings → DSCP. For mark 61 choose a proxy or a group of the profile there: Exodus adds separate listeners with it to the profile itself, there is no need to set up listeners by hand like in XKeen.

Traffic that bypasses the proxy (mark 62, excluded devices) keeps hardware acceleration and QoS of the router. Per-device speed limits and priorities of IntelliQoS do not apply to proxied traffic: the router itself sends it out.

#### Modes

TCP goes through Redirect and UDP through TPROXY by default. TPROXY for TCP on Keenetic needs port 443 of the router free: move the web interface of the router to another port on the Users and access page. TUN is not supported, TUN of the profile is turned off.

### Uninstall

```shell
curl -fsSL https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/keenetic/uninstall.sh | sh
```

With `KEEP_CONFIG=1` the settings, profiles and subscriptions in `/opt/etc/exodus` are kept. Entware packages are not removed, other applications may use them.

### Command Line

```shell
exodus start | stop | restart | status
exodus update_subscription <id>
exodus hard_update     # remove downloaded providers, update the subscription and restart
exodus debug           # report for an issue, server addresses and passwords are hidden
exodus web restart     # restart the web UI
exodus passwd          # change the password of the web UI
```

### Files

| Path | Purpose |
| --- | --- |
| `/opt/etc/exodus/config.json` | settings |
| `/opt/etc/exodus/mixin.yaml` | mixin file, merged into the profile on every start |
| `/opt/etc/exodus/profiles/`, `subscriptions/` | profiles and subscriptions |
| `/opt/etc/exodus/run/` | working directory of the core: profile for startup, providers, dashboard |
| `/opt/share/exodus/` | scripts and the web UI |
| `/opt/libexec/exodus/` | `mihomo` and `yq` |
| `/tmp/exodus/log/` | logs of the app, the core and the update |

### Subscriptions

- A subscription is downloaded again by its interval: set by hand in hours, or the one of the provider (`profile-update-interval`), otherwise every hour; `0` updates it only by the **Update** button. The start uses the saved file and does not wait for the provider.
- The running core gets a changed subscription without a restart, connections and chosen proxies are kept. A subscription that fails the check is not applied.
- `profile-title` of the provider becomes the name of the subscription. With `announce` a block with the announce appears on top of the Status page, with the logo from `profile-logo` and a **Support** button from `support-url`. Traffic and expiry come from `subscription-userinfo`.
- HWID headers (`x-hwid`, `x-device-os`, `x-ver-os`, `x-device-model`) are sent by default for panels with a device limit, their values are on Settings → Service.

## Asus / Asuswrt-Merlin

The web UI, the profiles, the subscriptions, DSCP and the command line are the same as on [Keenetic](#keenetic--netcraze), below are the differences.

### Requirements

- Asuswrt-Merlin on a Broadcom model with **Enable JFFS custom scripts and configs** (Administration → System), the installer turns it on. The stock firmware runs no user scripts: the rules are then restored only by the watcher, within 15 seconds after every restart of the firewall.
- Entware on a USB drive (ext4), installed with [amtm](https://github.com/decoderman/amtm) (`amtm` → `ep`), and about 70 MB free on it.
- Architectures: `arm64` (RT-AX86U, RT-AX88U, GT-AX6000 and other HND models) and `armv7` (RT-AX58U, RT-AC68U and others). Models without an FPU, like RT-AC68U, get the `armv5` build of the core.
- Other transparent proxies (XRAYUI and similar addons) stopped and removed from autostart.
- UDP through the proxy needs the TPROXY module of the firmware. Without it UDP goes directly and TCP is redirected, the app log tells about it.

### Install & Update

In the SSH console of the router (Administration → System → Enable SSH):

```shell
curl -fsSL https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/asuswrt/install.sh | sh
```

The variables are the same as on Keenetic, `REF` defaults to `asuswrt`. The installer installs `curl jq ca-bundle lighttpd lighttpd-mod-cgi` from Entware; iptables and ipset are of the firmware, they match its kernel. At the end it prints the address of the web UI, `http://192.168.50.1:9099/` with the default address of the router.

### How It Works

- The firmware restores its iptables tables without the rules of addons on every restart of the firewall. The installer adds a line marked `# exodus` to `/jffs/scripts/firewall-start` and `/jffs/scripts/nat-start`, right after the shebang, the lines of other addons are kept; they apply the rules again. The watcher checks them every 15 seconds too.
- `/jffs/scripts/unmount` stops the proxy before its USB drive is unmounted, the rules must not stay without the core.
- **Wi-Fi networks** are the radios (`wl0`, `wl1`, `wl2`) and the guest networks (`wl0.1` and others): the devices connected to them on this router, from `wl assoclist`, synced every 30 seconds. Clients of AiMesh nodes are not seen. Names of devices come from the client list of the router (`custom_clientlist`), DHCP and its network map.
- **Respect parental control**: the proxied traffic goes to the router itself, past the filtering of forwarded traffic, so it is checked by the parental control chain of the firmware (`PControls`): blocked devices and time scheduling apply to it too.
- `router.asus.com`, `www.asusrouter.com` and `www.asusnetwork.net` resolve to the router, names of the local domain are asked from the router.
- The route table of TPROXY is 7892: 111–115 belong to the VPN clients of Merlin.

### Migrating from Another Proxy

Stop the other addon (XRAYUI, a Clash or sing-box addon) and turn off its autostart, install Exodus and add the subscription of your provider on **Profiles**. A Mihomo (Clash Meta) config can be uploaded as a profile as it is, an Xray config does not fit.

### Uninstall

```shell
curl -fsSL https://raw.githubusercontent.com/prettyleaf/openwrt-exodus/asuswrt/uninstall.sh | sh
```

The lines of Exodus are removed from `/jffs/scripts`, the lines of other addons are kept. `KEEP_CONFIG=1` keeps `/opt/etc/exodus`.
