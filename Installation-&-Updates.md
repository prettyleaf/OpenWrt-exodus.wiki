## Install & Update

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