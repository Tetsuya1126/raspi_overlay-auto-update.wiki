# Watchdog

This project relies on systemd's built-in watchdog instead of watchdogd.

---

## Setup

```bash
sudo modprobe bcm2835_wdt
echo bcm2835_wdt | sudo tee /etc/modules-load.d/watchdog.conf

sudo nano /etc/systemd/system.conf
