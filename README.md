# Actions-ImmortalWrt-NanoPi-R1S-H5

[![LICENSE](https://img.shields.io/github/license/CrueChan/Actions-ImmortalWrt-NanoPi-R1S-H5?style=flat-square&label=LICENSE)](https://github.com/CrueChan/Actions-ImmortalWrt-NanoPi-R1S-H5/blob/main/LICENSE)
![GitHub Stars](https://img.shields.io/github/stars/CrueChan/Actions-ImmortalWrt-NanoPi-R1S-H5.svg?style=flat-square&label=Stars&logo=github)
![GitHub Forks](https://img.shields.io/github/forks/CrueChan/Actions-ImmortalWrt-NanoPi-R1S-H5.svg?style=flat-square&label=Forks&logo=github)

Automated GitHub Actions **Image Builder** workflow for **FriendlyARM NanoPi R1S-H5** (Allwinner H5 64-bit Cortex-A53, 512 MB RAM), running **ImmortalWrt 24.10.x (Linux 6.6 LTS)** out-of-the-box with dual Gigabit Ethernet, onboard RTL8189ES 2.4GHz Wi-Fi AP, PassWall + Xray + GeoIP/GeoSite rules, USB Samba4 & printer sharing, and automatic 2 GB TF card expansion.

---

## ✨ Highlights

- ⚡ **Fast Official Image Builder (~5 min)**: Builds directly from official ImmortalWrt `24.10.x` Image Builder and feeds — zero fragile third-party repositories, 100% reproducible.
- 🔄 **Automated Biweekly Releases**: Runs automatically on the **1st and 15th** of every month (`0 2 1,15 * *`), auto-tracking the latest `24.10.x` maintenance release along with fresh `luci-app-passwall`, `xray-core`, `v2ray-geoip`, and `v2ray-geosite` rule databases. Automatically retains the latest 6 production releases.
- 📶 **Out-of-the-Box Onboard Wi-Fi AP (`RTL8189ES`)**: Includes [`04-fix-rtl8189es-hostap`](files/etc/uci-defaults/04-fix-rtl8189es-hostap) to prevent the Linux 6.6 `cfg80211` `NL80211_CMD_DEL_INTERFACE` self-deadlock and binds `phy0`/`wlan0` in [`10-custom-settings`](files/etc/uci-defaults/10-custom-settings) to immunize against Kernel 6.x `mmc0`/`mmc1` async probe flips. Cold boot & `wifi reload` verified deadlock-free.
- 🔌 **Dual Gigabit Ethernet**: Onboard `dwmac-sun8i` (`eth0`, WAN) + Realtek vendor driver `kmod-usb-net-rtl8152-vendor` (`eth1`, LAN) both negotiated at `1000M/Full`.
- 🌡️ **Cool & Efficient**: Hardware-verified idle CPU temperature **41.5–45.8°C** (`schedutil`, `408–1296 MHz`) with **~374 MB available RAM** out of 492 MB.
- 💾 **USB & Storage Ready**: Pre-installed `Samba4`, `USB Printer`, `DiskMan`, and `resize2fs` with brick-proof two-stage **2.0 GB auto-resize** for `ext4` images.
- 🌐 **Global Multi-Language LuCI**: Built-in **English**, **简体中文 (`zh-cn`)**, **繁體中文 (`zh-tw`)**, **فارسی (`fa`)**, **Français (`fr`)**, **Русский (`ru`)**, and **Magyar (`hu`)**.
- 🛡️ **Cloud Static Assertions (A–F)**: Every CI build loop-mounts the generated `ext4` rootfs to assert `99-smart-resize` + `resize2fs`, `*8189es.ko`, `/etc/config/wireless`, `wpad`, `modules.d`, `04-fix-rtl8189es-hostap`, and `geoip.dat` / `geosite.dat` before publishing.

---

## ⚙️ Default Connection Info

| Parameter | Default Value |
| :--- | :--- |
| **LAN IP (Web UI / SSH)** | `192.168.2.1` |
| **Username / Password** | `root` / `password` |
| **Default Wi-Fi SSID** | `FriendlyWrt-<last 4 hex of MAC>` (2.4GHz, WPA2-PSK, Ch 6) |
| **Default Wi-Fi Password** | `password` |
| **WAN Port** | `eth0` (DHCP) |
| **LAN Port** | `eth1` (`br-lan`, static `192.168.2.1/24`) |
| **UPnP** | Enabled by default |

---

## 💾 Choosing Between `ext4` and `squashfs` Images

Each Release provides both `*-ext4-sdcard.img.gz` and `*-squashfs-sdcard.img.gz`:

| Image Format | Writable Space | Auto-Resize to 2 GB | Factory Reset (`firstboot`) | Recommended For |
| :--- | :--- | :---: | :---: | :--- |
| **`ext4-sdcard.img.gz`** | **~1.0 GB** out-of-the-box (`ROOTFS_PARTSIZE=1024`), partition auto-expanded to 2 GB on >2.2 GB cards | ✅ Partition auto-expanded (`99-smart-resize`) | Manual re-flash | Users mounting the TF card on Linux for offline inspection/backup or preferring a single writable ext4 rootfs. |
| **`squashfs-sdcard.img.gz`** *(Popular)* | **~750 MB** built-in writable **`overlay` (`rootfs_data`)** out-of-the-box (`ROOTFS_PARTSIZE=1024`) | ⏭️ Safely skipped (1 GB image already provides ~750 MB free overlay) | ✅ Built-in `firstboot` reset | Most users: read-only base + ~750 MB writable overlay for `opkg` apps/configs + one-click factory reset. Extra TF card space can be formatted in **DiskMan** as a 3rd partition for Samba shares. |

### How Two-Stage Smart Resize Works (`ext4` only)
1. On first boot, `/etc/uci-defaults/99-smart-resize` checks the TF card capacity:
   - **TF Card ≤ 2.2 GB**: Expands rootfs partition to **100%** of the card.
   - **TF Card > 2.2 GB**: Expands rootfs partition to **2.0 GB**, leaving the rest unallocated (available in **DiskMan** for Samba shares or data partitions without risking filling up `/`).
2. If the kernel requires a reboot to reflect the new partition table, the script triggers one automatic reboot (Stage 1), runs online `resize2fs` on the second boot (Stage 2), and deletes itself cleanly.

---

## 📋 Pre-installed Packages

| Category | Packages |
| :--- | :--- |
| **Hardware & Wireless** | `kmod-usb-net-rtl8152-vendor`, `kmod-rtl8189es`, `kmod-cfg80211`, `kmod-mac80211`, `wpad-mini` |
| **Proxy & Rules** | `luci-app-passwall`, `xray-core`, `v2ray-geoip`, `v2ray-geosite` *(note: `sing-box` is a hard dependency of `luci-app-passwall` in 24.10, disabled by default with 0 MB RAM usage)* |
| **USB & Storage** | `luci-app-samba4`, `luci-app-usb-printer`, `luci-app-diskman`, `resize2fs` |
| **Network & Utilities** | `luci-app-ddns`, `luci-app-upnp`, `luci-app-wol`, `luci-app-autoreboot`, `luci-app-ttyd`, `htop`, `ethtool` |
| **Theme & Languages** | `luci-theme-argon`, `luci-app-argon-config`, `en` (built-in), `zh-cn`, `zh-tw`, `fa`, `fr`, `ru`, `hu` |

---

## 📊 Hardware-Verified Version Matrix (NanoPi R1S-H5)

| Branch | Kernel | Dual-GbE (`eth0`+`eth1`) | `RTL8189ES` AP | Idle Temp / `cpufreq` | Status |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **ImmortalWrt `24.10.x`** *(Production)* | `6.6.159` | ✅ `1000M/Full` | ✅ Deadlock-free AP | `41.5–45.8°C` (`schedutil`) | **🏆 Primary Mainline** ([`build.yml`](.github/workflows/build.yml)) |
| **ImmortalWrt `21.02.7`** *(Legacy)* | `5.4.255` | ✅ `1000M/Full` | ✅ Working AP | `53.3°C` (`ondemand`) | **Manual Fallback** ([`build-legacy-21.02.yml`](.github/workflows/build-legacy-21.02.yml)) |
| **ImmortalWrt `25.12.2`** *(Rejected)* | `6.12.103` | ❌ `eth1` missing (USB deferred) | ❌ `wlan0` missing (`pwrseq` deferred) | ❌ `cpufreq-dt` deferred | **❌ Not Supported** (upstream Linux 6.12 H5 `R_PIO` regression) |

---

## 🚀 Flash & Upgrade Guide

### Fresh Installation (Recommended for First-Time Users)
1. Download `*-ext4-sdcard.img.gz` (or `*-squashfs-sdcard.img.gz`) from the latest [Releases](https://github.com/CrueChan/Actions-ImmortalWrt-NanoPi-R1S-H5/releases).
2. Flash directly to a TF card using **BalenaEtcher**, **Raspberry Pi Imager**, **Rufus**, or `gzip -dc <image>.img.gz | sudo dd of=/dev/sdX bs=4M conv=fsync`.
3. Insert the TF card into NanoPi R1S-H5 and power on. Wait ~60 seconds (on `ext4`, the first boot auto-resizes and reboots once).
4. Connect to `http://192.168.2.1` (`root` / `password`) or Wi-Fi `FriendlyWrt-XXXX` (`password`).

### Web Upgrade (Existing 24.10.x Users)
1. Download the matching `*-ext4-sdcard.img.gz` or `*-squashfs-sdcard.img.gz` (keep `.gz` compressed).
2. Go to **System** ➜ **Backup / Flash Firmware** ➜ **Flash new firmware image**, upload the `.img.gz`, check **Keep settings**, and flash.

---

## 🛠️ Customizing & Building

1. Fork this repository and enable **Actions** with **Read and write permissions** (`Settings` ➜ `Actions` ➜ `General` ➜ `Workflow permissions`).
2. Edit the `packages` list in [`.github/workflows/build.yml`](.github/workflows/build.yml) or customize first-boot scripts in `files/etc/uci-defaults/`.
3. Trigger **ImmortalWrt 24.10 Production Builder** manually from the **Actions** tab, or wait for the scheduled biweekly build (`0 2 1,15 * *`).

---

## 📜 License & Acknowledgements

Licensed under the [MIT License](LICENSE).

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) — Firmware base & Image Builder
- [Openwrt-Passwall](https://github.com/Openwrt-Passwall/openwrt-passwall) — PassWall proxy suite
- [jerrykuku/luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon) — Argon theme
- [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) — GitHub Actions workflow inspiration
