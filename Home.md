# Wiki
## OpenWrt
### Release

Push a tag starting with `v` (for example `v1.26.1`). The `release-packages` workflow builds the packages for every supported architecture and attaches `exodus_<arch>-<branch>.tar.gz` to the GitHub release, which is what the installer downloads.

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
# for opkg (OpenWrt 24.10)
opkg update && opkg install /tmp/exodus/mihomo-meta_*.ipk /tmp/exodus/exodus_*.ipk /tmp/exodus/luci-app-exodus_*.ipk
# for apk (OpenWrt 25.12 and SNAPSHOT)
apk update && apk add --allow-untrusted /tmp/exodus/mihomo-meta-[0-9]*.apk /tmp/exodus/exodus-[0-9]*.apk /tmp/exodus/luci-app-exodus-[0-9]*.apk
```

### Core

The installer asks which core to install when it runs in a terminal, `CORE=` chooses it without asking. Press Enter to keep the current one.

| Core | `CORE` | |
| --- | --- | --- |
| Mihomo Meta | `meta` | the latest stable release of [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo/releases), packaged as `mihomo-meta` and verified by sha256, the default |
| Mihomo Alpha | `alpha` | the latest development build of MetaCubeX/mihomo, [Prerelease-Alpha](https://github.com/MetaCubeX/mihomo/releases/tag/Prerelease-Alpha) |
| Prizrak-Core | `prizrak` | the latest release of [legiz-ru/Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core/releases), a fork of mihomo |

Alpha and Prizrak-Core are downloaded from their GitHub releases for the architecture of the router and replace the binary of `mihomo-meta`, the package itself stays installed as a dependency. The chosen core is saved in `/etc/config/nikki`: the next runs of the installer and the update page update it to the latest build. Choosing Mihomo Meta again brings back the stable core of the installed `mihomo-meta` version.

## Keenetic / Netcraze