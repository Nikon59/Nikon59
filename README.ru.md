# Вадим Калдузов

[English](README.md) | **Русский**

Студент. Основные интересы: системы Linux, разработка прошивок OpenWrt и системная конфигурация платформы AOSP.

## Вклад в Open Source

- **OpenWrt** — Добавил поддержку платы D-Link DIR-1260 Rev. R1 (MediaTek MT7621DAT) в [`openwrt/openwrt#25233`](https://github.com/openwrt/openwrt/pull/25233), адаптировав [исходный коммит сообщества](https://github.com/Lucky1openwrt/openwrt/commit/b03f52df9c7f1b5490607926dbf0256065705f24) под актуальную ветку `main`. Настроил разметку всего объёма 128 МБ NAND (вместо ограничения в 40 МБ), смещения MAC-адресов через `nvmem-cells`, `label-mac-device`, кнопки/светодиоды GPIO, поддержку USB 2.0 host и подпись образов `sign-dlink-ru` (`mt7621_dlink_dir-1260-r1.dts`, `mt7621.mk`, `01_leds`, `platform.sh`). Проверил на устройстве загрузку, Ethernet, Wi-Fi 2.4/5 ГГц, USB host, `sysupgrade` и совместимость с официальными пакетами `kmod`.
- **GrapheneOS** — Добавил опцию переопределения `CarrierConfigManager.KEY_CARRIER_SUPPORTS_SS_OVER_UT_BOOL` (`UtSupplementaryServicesAvailable`) в Carrier Settings Overrides в [`GrapheneOS/platform_packages_apps_Settings#479`](https://github.com/GrapheneOS/platform_packages_apps_Settings/pull/479) (`CarrierConfigOverrideOptions.kt`, `strings_ext.xml`) для работы переадресации и ожидания вызова поверх IMS на операторах и MVNO с принудительным VoLTE/VoNR без отката в 2G/3G. Проверено на Pixel 7 (`panther`) через `dumpsys carrier_config`.

## Окружение и технический бэкграунд

- **Linux и Embedded:** Ежедневное использование и настройка дистрибутивов на базе Arch (Arch Linux, CachyOS, Manjaro); базовый опыт работы с Debian. Сборка OpenWrt из исходного кода (Buildroot), настройка Linux Device Tree (DTS) и разметки NAND/UBI на платформе MediaTek MT7621.
- **Android / AOSP:** Доработка системных настроек и переопределений `CarrierConfig` в GrapheneOS (`Settings`).
- **Контейнеры и мониторинг (базовый / учебный уровень):** Запуск Docker-контейнеров с пробросом портов; базовое развёртывание Zabbix в рамках учебной задачи и просмотр метрик в готовых дашбордах Grafana/Prometheus.
- **Системы Windows:** Установка ОС (Windows 95–11, Windows Server 2008 R2–2022), базовая настройка (локальные групповые политики, брандмауэр Windows, сетевые папки SMB) и восстановление целостности системы (`DISM`, `SFC`).
- **Инструменты и скриптинг:** Git, Bash, Python, ADB, Docker.

## Контакты

- Email: vadimkalduzov05@gmail.com
