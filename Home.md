Welcome to the raspi_overlay-auto-update wiki!

# OverlayFS Safe Auto Update

This project provides a safe, fault-tolerant update mechanism for
Raspberry Pi / Debian systems using OverlayFS and systemd.

---

## Key Features
- Atomic 2-stage update flow
- Overlay write protection
- Scheduled auto updates (systemd timer)
- Cooldown protection
- LED and watchdog status monitoring
- Dry-run simulation mode

---

## Quick Install

```bash
git clone https://github.com/Tetsuya1126/raspi_overlay-auto-update.git
cd raspi_overlay-auto-update
sudo bash install.sh

---

## Dry-run

sudo overlay-auto-update.sh --dry-run
