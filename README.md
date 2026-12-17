# Vₘₐₓ ROM
### Tailor-made for the V30, based on LineageOS 22.2 (Android 15)
[How to install](#installation) | [Releases](https://github.com/cLick1338/vmax/releases) | [Other info](#other-info) | [XDA thread](https://xdaforums.com/t/rom-official-15-vmax-purpose-built-for-v30-joan.4807240/)

<img width="160" alt="1-lockscreen" src="https://github.com/user-attachments/assets/67e9e4d5-c37b-4a98-92a2-08314bb675a8" /><img width="160" alt="2-quick-settings" src="https://github.com/user-attachments/assets/9f7215a6-3585-43be-96a7-462ad830d231"/><img width="160" alt="3-quad-dac" src="https://github.com/user-attachments/assets/8558476a-05f3-428e-a3cf-8f21ff190dab" /><img width="160" alt="4-gamma-correction" src="https://github.com/user-attachments/assets/52af7eaf-20e6-4392-946a-d982956823b3" />

<img width="160" alt="5-recents" src="https://github.com/user-attachments/assets/417f1ee8-0a53-4d25-bd39-f099c4f1526a" /><img width="160" alt="6-sound-settings" src="https://github.com/user-attachments/assets/613a5b85-9761-4e70-be7b-9e856907ffdd" /><img width="160" alt="7-filter-designer" src="https://github.com/user-attachments/assets/334e21a8-267c-40d2-898f-1c0f06c4e77e" /><img width="160" alt="8-system-update" src="https://github.com/user-attachments/assets/45a505e4-bc08-41dd-be06-4986f658d145" />

**Quad DAC: Bit-perfect audio up to 352.8kHz/32-bit, 384kHz/24-bit & DSD128 (DoP)***
- Quad DAC QS tile and menu show the current status (sample rate, bit depth, impedance)
- More reliable impedance detection & override modes
- Extra FIR filters and a filter designer
- Up to 50 volume steps with DVC support and AVC configuration
- Reduced noises and pops when mode switching + other bug fixes

**Display improvements:**
- Display panel gamma calibration: OLED "black crush" issue resolved
- Resolution switching (panel-level)
- Automatic color mangement with wide gamut and HDR support with SDR coexistence**
- Improved brightness ramp, lower minimum and HBM (high brightness mode)

**Improved smoothness & responsiveness with equal or better battery life; Improved memory.**

And more:
- Delta OTA updates with boot image updating optional
- Upgraded Trebuchet Launcher
- Dual speakers mode with stereo in landscape and PBE
- Quick settings & brightness slider customization (System -> Status bar)
- 3 button navigation customization (size & color)
- Spoofing against custom ROM detection (System -> Spoofing)
- Better lockscreen charging info
- CRT screen off animation
- FM radio works unplugged & has speaker output
- Red light Night Light mode
- & Many others

<sub> \* Requires compatible, properly configured players (most work). DSD/DoP requires special support (Contacted Poweramp dev and got DoP support in latest Poweramp; UAPP will not get support for now)</sub>

<sub> \** Wide gamut & HDR requires compatible apps. Chrome browsers may need certain flags.</sub>

---
### Installation
TL;DR flash the recovery then the ROM

1. You need a V30 "joan" model with an **unlocked bootloader** and a computer with **adb+fastboot**
2. [Download the latest release](https://github.com/cLick1338/vmax/releases) on the computer
3. **Back up** everything important from your phone; To avoid FRP issues you should disable the screen lock and remove Google accounts
4. Reboot to fastboot/bootloader and fastboot **flash recovery** the recovery.img (can use LOS recovery but unattended OTA updates do not work with it)
5. Reboot to recovery, **full wipe** (only if you're coming from another ROM) then Apply update -> Apply from ADB -> **adb sideload the ROM** zip
6. Flash GApps if you need them. Recommend [Lite GApps](https://litegapps.github.io/) 15.0 - [Lite](https://sourceforge.net/projects/litegapps/files/litegapps/arm64/35/lite/2026-10-01/LiteGapps-arm64-15.0-20261001-official.zip/download) or [Core](https://sourceforge.net/projects/litegapps/files/litegapps/arm64/35/core/2026-10-01/LiteGapps-core-arm64-15.0-20261001-official.zip/download) package
7. **Reboot** and enjoy!
---
### Other info
- If you need root (besides the available adb root) only use methods that patch boot.img; Vmax has a custom kernel, using any other kernel will break features.
- Youtube uses VP9 Profile 2 for HDR which is SW-decode-only on SD835; Performance has been improved up to 720p60/1080p30 but there are still issues and SW decode has inherently high power usage. Use HEVC files for HW decoded HDR.
