# Platform support table

Some platforms may not be tested with the latest version yet. Please wait until this table gets updated or make a compatibility report on the Issues page. The corresponding Satchel:Two version will be updated once it has been tested. Most compatibility assessments are done on a fresh install of the OS with the exception of when it's unfeasible for me to do. 

| Platform | Satchel:Two Version | Python Version | Status | Extra Notes |
| --- | --- | --- | --- | --- |
| Windows 11 | 1.2a - Bucket | 3.15.3 | SUPPORTED | |
| Windows 10 | 1.1a - Backpack | 3.14.4 | SUPPORTED | |
| Windows 8.1 / 8 | 1.1a - Backpack | 3.8.10 | SUPPORTED | May encounter some issues due to flaky legacy support currently |
| Windows 7 | 1.1a - Backpack | 3.8.10 | LEGACY SUPPORT | May encounter some issues due to flaky legacy support currently |
| Windows Vista | 1.1a - Backpack | 3.8.10 | LEGACY SUPPORT | Flaky legacy support again |
| Windows XP 64-Bit | 1.1a - Backpack | 3.8.10 | LEGACY SUPPORT | Needs OneCoreAPI to run Python 3.8.10 but works |
| MacOS Golden Gate | 1.1a - Backpack | 3.15.2 | SUPPORTED | Source was written on MacOS and supports it best |
| MacOS Tahoe ARM | 1.1a - Backpack | 3.14.2 | SUPPORTED | |
| MacOS Ventura x86 | 1.1a - Backpack | 3.14.2 | SUPPORTED | |
| Debian 13 Trixie | 1.1a - Backpack | 3.13.5 | SUPPORTED | TKinter needs to be installed via `sudo apt install python3-tkinter` |
| Fedora 45 | 1.2a - Bucket | 3.15.3 | PARTIAL SUPPORT | See notes below for package requirements |
| Asahi Linux (Fedora) | 1.1a - Backpack | 3.14.2 | SUPPORTED | Pillow and Tkinter need to be installed using DNF |
| Linux Mint | | | UNTESTED | Should work fine, that's just Mint for you. |
| Pop!_OS 24.04 LTS | 1.0b - Suitcase | 3.14.2 | SUPPORTED | |
| Raspberry Pi OS | 1.1a - Backpack | 3.13.5 | SUPPORTED | Wait... RPiOS is Debain-based? Always has been. |
| Arch based Distros | | | UNTESTED | I've never used Arch and haven't had the patience to install it for testing |

# Processors known to work

| Processor name | Architecture | Release year | Compatibility |
| --- | --- | --- | --- |
| Apple M2 Pro | ARMv8.6-A | 2023 | Fully Compatible |
| Apple M4 | ARMv9.2-A | 2024 | Fully Compatible |
| Intel Core i5-1145G7 | x86_64 (Tiger Lake) | 2021 | Fully Compatible |
| Intel Core i7-8700K | x86_64 (Coffee Lake) | 2017 | Fully Compatible |
| Intel Core i5-560M | x86_64 (Nehalem/Arundale) | 2010 | Legacy Support |
| Intel Core i3-10100 | x86_64 (Comet Lake) | 2020 | Fully Compatible |
| Intel Core 2 Duo P8600 | x86_64 (Penryn) | 2008 | Legacy Support |
| nVidia Tegra X1 | ARMv8-A | 2015 | Fully Compatible |
| IBM "Espresso" | PPC | 2012 | Support in progress |

# DPI Scaling Issues

Due to unexplainable reasons (I have consulted both Pillow and TkinterWeb's dev teams), Images and the HTML viewer will display at half resolution on a retina display, leaving some texture filtering-like artifacts on images and an unsharp HTML font. I have no idea why this happens, most likely due to how TKinter and it's derivatives handle resolution scaling, but I can't fix the issue myself. On Non-Retina displays, everything works just fine. Here's an image below to demonstrate (Far left: Tk, Middle left: CTk, Middle right: C2k, Far right: GIMP)

<img width="527" height="121" alt="Screenshot 2026-12-09 at 1 12 19 pm" src="https://github.com/user-attachments/assets/87e90f3b-d025-4009-9c36-5217e6fc5224" />

Furthermore, on Windows, DPI Scaling is off by default. When enabled, the images used will degrade in quality just like MacOS Retina displays, and the homework viewer will be off center. This is more of a TkinterWeb issue, and I will get round to checking with their team on this issue at some point.

# RHEL, Fedora, CentOS and Rocky Linux
Any Red-Hat based distro needs to have Tkinter and Pillow installed via DNF:
sudo dnf install python3-tk python3-pillow python3-pillow-tk

# Legacy support
Legacy support is intended for older Windows systems running Python 3.8.10, such as Windows 7 and Vista and supports Backpack at the LATEST (Future releases require Python 3.13 or newer). For Windows XP, only 64-Bit is supported as it is NECESSARY for library support. Continuing, OneCoreAPI is required on XPx64 to get Python 3.8.10 working as Python 3.4 cannot run the required libraries. 