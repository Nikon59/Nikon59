# Vadim Kalduzov

**English** | [Русский](README.ru.md)

Computer Science student. Interested in Linux systems, OpenWrt firmware development, and AOSP platform configuration.

## Upstream Contributions

- **OpenWrt** — Added board support for the D-Link DIR-1260 Rev. R1 (MediaTek MT7621DAT) in [`openwrt/openwrt#25233`](https://github.com/openwrt/openwrt/pull/25233), adapting an [initial community commit](https://github.com/Lucky1openwrt/openwrt/commit/b03f52df9c7f1b5490607926dbf0256065705f24) (July 2025) to `main` and porting it to `25.12.x`. Retained the 128 MB NAND capacity and `sign-dlink-ru` factory image signing; reworked `nvmem-cells` MAC offsets (`0x4`/`0x8004` replacing `0xe006`) and `factory` `nvmem-layout` (`eeprom@0` expanded to `0x4da8`), moved WAN from `gmac1`/`ethphy4` to DSA `switch0` `port@4` (`label-mac-device = &wan`), adjusted NAND layout (writable `config`, `129280k` firmware + `512 KB` `reserve`), added `kmod-mt7615e`, fixed `.dts` permissions (`100644`), and updated LED names, `failsafe`/`upgrade` aliases, and `01_leds` `link tx rx` trigger (`mt7621_dlink_dir-1260-r1.dts`, `mt7621.mk`, `01_leds`, `platform.sh`). Verified boot, Ethernet, 2.4/5 GHz Wi-Fi, USB host, `sysupgrade`, and official `kmod` compatibility on hardware (3/4 LEDs working; 5 GHz Wi-Fi LED stays off on both the original and adapted patches).
- **GrapheneOS** — Added an optional `CarrierConfigManager.KEY_CARRIER_SUPPORTS_SS_OVER_UT_BOOL` override (`UtSupplementaryServicesAvailable`) to Carrier Settings Overrides in [`GrapheneOS/platform_packages_apps_Settings#479`](https://github.com/GrapheneOS/platform_packages_apps_Settings/pull/479) (`CarrierConfigOverrideOptions.kt`, `strings_ext.xml`), enabling IMS-based call forwarding and call waiting on carriers/MVNOs with forced VoLTE/VoNR without falling back to 2G/3G. Verified on Pixel 7 (`panther`) via `dumpsys carrier_config`.

## Environment & Technical Background

- **Linux & Embedded:** Daily use of Arch-based distributions (Arch Linux, CachyOS, Manjaro); basic familiarity with Debian. Building OpenWrt from source (Buildroot), Linux Device Tree (DTS) configuration, and NAND/UBI flash layout on MediaTek MT7621 targets.
- **Android / AOSP:** System settings and `CarrierConfig` overrides in GrapheneOS (`Settings`).
- **Containers & Monitoring (Basic / Lab):** Running Docker containers with port forwarding; basic Zabbix deployment for coursework and metric inspection on existing Grafana/Prometheus dashboards.
- **Windows Systems:** OS installation (Windows 95–11, Windows Server 2008 R2–2022), basic configuration (Local Group Policy, Windows Firewall, SMB shares), and system integrity recovery (`DISM`, `SFC`).
- **Tools & Scripting:** Git, Bash, Python, ADB, Docker.

## Contact

- Email: vadimkalduzov05@gmail.com
