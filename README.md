# 🚀 Arch Desktop — Arch Linux Post-Install: Plasma Minimal / Hyprland

![Arch Linux](https://img.shields.io/badge/Arch_Linux-blue?logo=arch-linux&logoColor=white)
![Plasma](https://img.shields.io/badge/Plasma_Minimal-1793d1?logo=kde&logoColor=white)
![Hyprland](https://img.shields.io/badge/Hyprland-black?logo=wayland&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square&logo=open-source-initiative)](LICENSE)

**Plasma Minimal OR Hyprland — your choice!**

This guide assumes you already have a **base Arch Linux system installed**  
👉 See [Arch-Aegis](https://github.com/joan31/arch-aegis) for a secure and minimal base install.

We will cover **common setup steps**, then branch into two chapters: **Plasma Minimal** or **Hyprland**.

---

## 📚 Table of Contents
- [⚙️ Common Setup](#️-common-setup-de-wm-independent)
- [🖥️ Plasma Minimal Setup](#️-plasma-minimal-setup)
  - [🖼️ Plasma Desktop](#️-plasma-desktop)
  - [📦 Core Apps](#-core-apps)
  - [📦 Optional Apps](#-optional-apps)
  - [🌡️ Intel Thermal Management (Optional)](#️-intel-thermal-management-optional)
  - [🪟 Enable Display Manager (Plasma Login Manager)](#-enable-display-manager-plasma-login-manager)
- [🌌 Hyprland Setup](#-hyprland-setup)
  - [🖼️ Hyprland Environment](#️-hyprland-environment)
  - [📦 Core Apps](#-core-apps-1)
  - [🔊 Audio & Bluetooth Extras](#-audio--bluetooth-extras)
  - [🎨 Theming & Keyring](#-theming--keyring)
- [👤 Create User](#-create-user)
- [📦 AUR & User Apps (as regular user)](#-aur--user-apps-as-regular-user)

---

## ⚙️ Common Setup (DE/WM Independent)

### 🎮 Drivers & Graphics

```bash
pacman -S --needed {,lib32-}{mesa,vulkan-radeon} xorg-{xwayland,xrandr}
```

> **mesa / lib32-mesa**: OpenGL drivers for AMD GPUs (32-bit support for gaming)  
> **vulkan-radeon / lib32-vulkan-radeon**: Vulkan RADV drivers for AMD GPUs (32-bit support for gaming)  
> **xorg-xwayland**: Run X11 apps inside Wayland  
> **xorg-xrandr**: Multi-monitor setup

### 🔊 Audio System

```bash
pacman -S --needed pipewire pipewire-{pulse,jack} wireplumber
```

> **PipeWire**: Audio & video server  
> **pipewire-pulse**: PulseAudio compatibility  
> **pipewire-jack**: JACK compatibility  
> **wireplumber**: Session manager for PipeWire

### 🛠️ Shell, Tools & Utilities

```bash
pacman -S --needed zsh git fastfetch htop btop eza bat less tree colordiff man-db \
  lf bc lm_sensors 7zip fwupd xdg-user-dirs
```

> **zsh**: modern shell  
> **git**: version control  
> **fastfetch**: system info in terminal  
> **htop / btop**: system monitors  
> **eza**: modern replacement for `ls`  
> **bat**: modern replacement for `cat`  
> **less / tree / colordiff**: file browsing & diff tools  
> **man-db**: manual pages  
> **lf**: terminal file manager  
> **bc**: command line calculator  
> **lm_sensors**: hardware sensors  
> **7zip**: compression  
> **fwupd**: firmware updater  
> **xdg-user-dirs**: user directories

### 🔤 Fonts

```bash
pacman -S --needed ttf-{dejavu,liberation,nerd-fonts-symbols} noto-fonts{,-{emoji,cjk,extra}}
```

> **DejaVu / Liberation**: standard system fonts (compatibilité + fallback)  
> **Noto Fonts**: large Unicode coverage (emoji, CJK, extra scripts)  
> **Nerd Fonts Symbols**: icons for terminal (powerline, dev, etc.)

### 🌐 Web, Office & Notifications

```bash
pacman -S --needed firefox{,-i18n-fr} libnotify libreoffice-fresh{,-fr} hunspell-{fr-comprehensive,es_es,en_us} \
  gimp keepassxc discord
```

> **Firefox**: web browser  
> **firefox-i18n-fr**: Firefox french interface language  
> **libnotify**: Firefox notifications support  
> **LibreOffice Fresh**: office suite (optional french interface language)  
> **hunspell-xxx**: spell-check dictionaries (French, Spanish, English)  
> **GIMP**: image editor  
> **KeePassXC**: password manager  
> **Discord**: voice and text chat

### 🕹️ Gaming

```bash
pacman -S --needed steam {,lib32-}{gamemode,mangohud} gamescope
```

> **steam**: Steam client  
> **gamemode / lib32-gamemode**: optimize performance while gaming  
> **mangohud / lib32-mangohud**: FPS overlay and performance metrics  
> **gamescope**: optional gaming micro-compositor for resolution scaling, FSR, FPS limiting, HDR, and game isolation

---

## 🖥️ Plasma Minimal Setup

### 🖼️ Plasma Desktop

```bash
pacman -S --needed aurorae bluedevil breeze breeze-cursors breeze-gtk breeze-plymouth drkonqi \
  kactivitymanagerd kde-cli-tools kde-gtk-config kdecoration kdeplasma-addons \
  kglobalacceld kinfocenter kmenuedit knighttime kpipewire kscreen kscreenlocker \
  ksshaskpass ksystemstats kwallet-pam kwayland kwin layer-shell-qt libkscreen libksysguard \
  libplasma milou ocean-sound-theme oxygen oxygen-cursors oxygen-sounds plasma-activities \
  plasma-activities-stats plasma-browser-integration plasma-desktop plasma-disks \
  plasma-firewall plasma-integration plasma-login-manager plasma-nm plasma-pa \
  plasma-systemmonitor plasma-workspace plasma-workspace-wallpapers plasma5support \
  plymouth-kcm polkit-kde-agent powerdevil qqc2-breeze-style spectacle systemsettings \
  union xdg-desktop-portal-kde
```

> **aurorae**: window decoration engine  
> **bluedevil**: Bluetooth integration  
> **breeze / breeze-cursors / breeze-gtk / breeze-plymouth**: default KDE themes  
> **drkonqi**: crash handler  
> **kactivitymanagerd**: activity manager daemon  
> **kde-cli-tools**: command-line tools for KDE  
> **kde-gtk-config**: GTK theme integration  
> **kdecoration**: window decoration library  
> **kdeplasma-addons**: extra widgets and applets   
> **kglobalacceld**: global shortcut daemon  
> **kinfocenter**: system information center  
> **kmenuedit**: application menu editor  
> **knighttime**: helpers for scheduling the dark-light cycle  
> **kpipewire**: PipeWire integration for Plasma  
> **kscreen**: display configuration  
> **kscreenlocker**: screen locker  
> **ksshaskpass**: graphical SSH authentication/passphrase prompt for Plasma; also an optional dependency of `code` for SSH authentication  
> **ksystemstats**: system statistics service  
> **kwallet-pam**: PAM integration to automatically unlock KWallet when opening the Plasma session  
> **kwayland**: Wayland support libraries  
> **kwin**: Wayland window manager and compositor  
> **layer-shell-qt**: layer-shell protocol support for Qt  
> **libkscreen**: backend for display management  
> **libksysguard**: system monitor libraries  
> **libplasma**: Plasma core libraries  
> **milou**: search widget (KRunner frontend)  
> **ocean-sound-theme / oxygen-sounds**: sound themes  
> **oxygen**: Oxygen widget style  
> **oxygen-cursors**: Oxygen cursors  
> **plasma-activities / plasma-activities-stats**: activity management and usage statistics  
> **plasma-browser-integration**: browser integration with Plasma  
> **plasma-desktop**: main Plasma desktop shell  
> **plasma-disks**: monitor disk health (SMART)  
> **plasma-firewall**: firewall management GUI  
> **plasma-integration**: Qt integration in Plasma  
> **plasma-login-manager**: Plasma display manager, used instead of SDDM  
> **plasma-nm**: NetworkManager integration and network applet  
> **plasma-pa**: PipeWire/PulseAudio volume control applet  
> **plasma-systemmonitor**: system monitoring application  
> **plasma-workspace / plasma-workspace-wallpapers**: Plasma workspace and wallpapers  
> **plasma5support**: compatibility libraries for legacy Plasma 5 components  
> **plymouth-kcm**: Plasma settings module for Plymouth  
> **polkit-kde-agent**: PolicyKit authentication agent  
> **powerdevil**: power management daemon  
> **qqc2-breeze-style**: Breeze style for Qt Quick Controls 2  
> **spectacle**: screenshot and screen capture utility  
> **systemsettings**: Plasma system configuration tool  
> **union**: KDE application style providing unified theming for Qt Widgets and Qt Quick applications  
> **xdg-desktop-portal-kde**: desktop portal implementation for KDE/Wayland

### 📦 Core Apps

```bash
pacman -S --needed code kcalc dolphin kdegraphics-thumbnailers ffmpegthumbs ark kwallet konsole \
  partitionmanager gwenview okular kdeconnect vlc{,-plugins-{base,extra}} \
  tesseract-data-{fra,eng,spa}
```

> **code**: open-source build of Visual Studio Code  
> **kcalc**: calculator  
> **dolphin**: KDE file manager  
> **kdegraphics-thumbnailers**: PDF and PostScript thumbnails in Dolphin  
> **ffmpegthumbs**: video thumbnails in Dolphin  
> **ark**: archive manager  
> **kwallet**: KDE system credential store, used by applications such as kDrive to securely persist authentication credentials/tokens (KDE system keyring)  
> **konsole**: KDE terminal emulator  
> **partitionmanager**: KDE utility to manage disks, partitions and file systems  
> **gwenview**: image viewer  
> **okular**: document and PDF viewer  
> **kdeconnect**: integration and communication with smartphones  
> **vlc / vlc-plugins-base / vlc-plugins-extra**: multimedia player with essential plugins, FFmpeg codecs, hardware acceleration (VA-API), H.264/AVC and H.265/HEVC encoders  
> **tesseract-data-fra / tesseract-data-eng / tesseract-data-spa**: French, English and Spanish language data for the Tesseract OCR engine, enabling text recognition and extraction from images and scanned documents

### 📦 Optional Apps

```bash
pacman -S --needed featherpad kup bup rsync merkuro marble power-profiles-daemon
```

> **featherpad**: Lightweight Qt-based text editor offering a simple, Notepad-like interface. Supports tabs, syntax highlighting, and search/replace while remaining fast and minimal. Integrates well with KDE Plasma through Qt theming.  
> **kup**: KDE backup scheduler and frontend integrated with Plasma. It supports automatic backups of user data to another disk or storage location, with two backup modes.  
> **bup**: Kup dependency for versioned and incremental backups, allowing recovery of previous file versions.  
> **rsync**: Kup dependency for synchronized backups, maintaining a copy of files at the backup destination.  
> **merkuro**: Modern KDE personal information management suite based on Qt and Kirigami, providing calendar, task and contact management through Akonadi, with CalDAV and CardDAV synchronization support.  
> **marble**: KDE virtual globe and world atlas with OpenStreetMap integration, geographical search, route planning and offline map support.  
> **power-profiles-daemon**: Power profile management for laptops, integrated with Plasma PowerDevil (Performance / Balanced / Power Save).

### 🌡️ Intel Thermal Management (Optional)

```bash
pacman -S --needed thermald
```

> **thermald**: Thermal management daemon designed for supported Intel platforms. Dynamically manages thermal limits to prevent overheating and maintain system stability. Particularly useful for laptops.

- Enable and start the thermal management service:

```bash
systemctl enable --now thermald.service
```

> **Note:** This step is intended for supported Intel platforms and is generally unnecessary on AMD systems.

### 🪟 Enable Display Manager (Plasma Login Manager)

```bash
systemctl enable plasmalogin.service
```

> Enable Plasma Login Manager as the graphical login manager.

---

## 🌌 Hyprland Setup

### 🖼️ Hyprland Environment

```bash
pacman -S --needed hyprland awww waybar rofi mako hypridle hyprlock wl-clipboard cliphist \
  grim slurp swappy qt{5,6}ct qt5-wayland xdg-{desktop-portal-{gtk,hyprland}}
```

> **hyprland**: window manager (Wayland)  
> **awww**: wallpaper manager  
> **waybar**: status bar  
> **rofi**: app launcher  
> **mako**: notifications daemon  
> **hypridle**: idle management  
> **hyprlock**: screen lock  
> **wl-clipboard / cliphist**: clipboard tools  
> **grim / slurp / swappy**: screenshot utilities  
> **qt5ct / qt6ct**: Qt 5/6 appearance configuration (themes, fonts, icons)  
> **qt5-wayland**: Native Wayland platform plugin for Qt 5 applications (Qt 6 Wayland support is included in qt6-base)  
> **xdg-desktop-portal-gtk / xdg-desktop-portal-hyprland**: XDG portals (GTK needed for file-picker)

### 📦 Core Apps

```bash
pacman -S --needed foot thunar imv mpv mpv-mpris playerctl
```

> **foot**: terminal 
> **Thunar**: file manager  
> **imv**: image viewer  
> **mpv**: video player  
> **mpv-mpris**: MPRIS support for mpv  
> **playerctl**: media player controller

### 🔊 Audio & Bluetooth Extras

```bash
pacman -S --needed pulsemixer bluez-utils cava
```

> **pulsemixer**: terminal audio mixer  
> **bluez-utils**: Bluetooth tools  
> **cava**: audio visualizer

### 🎨 Theming & Keyring

```bash
pacman -S --needed gnome-keyring gnome-themes-extra gtk-engine-murrine xsettingsd
```

> **gnome-keyring**: system credential store, used by applications such as kDrive to securely persist authentication credentials/tokens  
> **gnome-themes-extra**: extra GTK themes  
> **gtk-engine-murrine**: GTK2 theme engine  
> **xsettingsd**: XSettings daemon for GTK themes

---

## 👤 Create User

### 🔹 Create a regular user

```bash
useradd -m -G wheel,gamemode,games -c 'Joan' -s /bin/zsh joan
passwd joan
```

> **wheel**: administrative privileges through sudo, when enabled in sudoers  
> **gamemode**: access to GameMode performance optimizations  
> **games**: access to resources restricted to the games group

### 🔹 Optional supplementary groups

Depending on the installed packages and intended usage, additional group memberships may be required.

**🎛️ Professional Audio / Low-latency Audio**

```bash
pacman -S --needed realtime-privileges
usermod -aG realtime joan
```

> **realtime**: grants real-time scheduling and memory locking privileges through PAM resource limits, useful for low-latency audio processing with PipeWire, JACK and DAWs.

**🖥️ Virtualization (QEMU/KVM & libvirt)**

```bash
usermod -aG libvirt joan
```

> **libvirt**: allows authorized users to manage system-wide virtual machines through libvirt, using tools such as virt-manager and virsh.

These optional groups are created by their respective packages and must exist before adding the user to them.

Group membership changes require a new login session to take effect.

---

## 📦 AUR & User Apps (as regular user)

All commands in this section must be executed as a regular user, not as root.

### 🛠️ Install AUR Helper (yay)

```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
cd ..
rm -rf yay
```

### 🔄 Update

```bash
yay
```

### 🎉 Install User Applications

```bash
yay -S arch-update ventoy-bin proton-ge-custom-bin kdrive-bin
```

> **arch-update**: Arch Linux update notifier  
> **ventoy-bin**: bootable USB creation tool  
> **proton-ge-custom-bin**: custom Proton build for gaming  
> **kdrive-bin**: Infomaniak kDrive client

---

✅ Done! Choose **Plasma Minimal** or **Hyprland**, depending on your workflow 🎉
