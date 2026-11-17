# Platform support table

Some platforms may not be tested with the latest version yet. Please wait until this table gets updated or make a compatibility report on the Issues page. The corresponding Satchel:Two version will be updated once it has been tested. Most compatibility assessments are done on a fresh install of the OS with the exception of when it's unfeasible for me to do. 

| Platform | Satchel:Two Version | Python Version | Status | Extra Notes |
| --- | --- | --- | --- | --- |
| Windows 11 | 1.1a - Backpack | 3.14.4 | SUPPORTED | |
| Windows 10 | 1.1a - Backpack | 3.14.4 | SUPPORTED | |
| Windows 8.1 / 8 | 1.1a - Backpack | 3.8.10 | PARTIAL SUPPORT | May encounter some issues due to flaky legacy support currently |
| Windows 7 | 1.1a - Backpack | 3.8.10 | PARTIAL SUPPORT | May encounter some issues due to flaky legacy support currently |
| Windows Vista | 1.1a - Backpack | 3.8.10 | PARTIAL SUPPORT | Flaky legacy support again |
| Windows XP 64-Bit | 1.1a - Backpack | 3.8.10 | PARTIAL SUPPORT | Needs OneCoreAPI to run Python 3.8.10 but works |
| MacOS Golden Gate | 1.1a - Backpack | 3.14.2 | SUPPORTED | Source was written on MacOS and supports it best |
| MacOS Tahoe ARM | 1.1a - Backpack | 3.14.2 | SUPPORTED | |
| MacOS Ventura x86 | 1.1a - Backpack | 3.14.2 | SUPPORTED | |
| Debian 13 Trixie | 1.1a - Backpack | 3.13.5 | SUPPORTED | TKinter needs to be installed via `sudo apt install python3-tkinter` |
| Fedora 45 | 1.1a - Backpack | 3.14.2 | PARTIAL SUPPORT | See notes below for package requirements |
| Asahi Linux (Fedora) | 1.1a - Backpack | 3.14.2 | SUPPORTED | Pillow and Tkinter need to be installed using DNF |
| Linux Mint | | | UNTESTED | Should work fine, that's just Mint for you. |
| Pop!_OS 24.04 LTS | 1.0b - Suitcase | 3.14.2 | SUPPORTED | |
| Raspberry Pi OS | 1.1a - Backpack | 3.13.5 | SUPPORTED | Wait... RPiOS is Debain-based? Always has been. |
| Arch based Distros | | | UNTESTED | I've never used Arch and haven't had the patience to install it for testing |

# RHEL, Fedora, CentOS and Rocky Linux
Any Red-Hat based distro needs to have Tkinter and Pillow installed via DNF:
sudo dnf install python3-tk python3-pillow python3-pillow-tk

# Legacy support
Legacy support is intended for older Windows systems running Python 3.8.10, such as Windows 7 and Vista and supports Backpack at the LATEST (Future releases require Python 3.13 or newer). For Windows XP, only 64-Bit is supported as it is NECESSARY for library support. Continuing, OneCoreAPI is required on XPx64 to get Python 3.8.10 working as Python 3.4 cannot run the required libraries. 