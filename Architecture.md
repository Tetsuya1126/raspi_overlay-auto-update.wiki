
---

---

## 🧠 Architecture.md

```markdown
# Architecture

This system is built around:

- systemd service + timer
- OverlayFS
- Stage-based state machine
- Cooldown window
- Watchdog fail-safe recovery

The goal is to guarantee:

- Safe upgrade
- SD card protection
- Automatic overlay recovery

---

## Core files

| File | Purpose |
|------|----------|
| overlay-auto-update.sh | Main controller |
| overlay-auto-update.timer | Weekly scheduler |
| overlay-auto-update.service | Controlled execution |
| STATE_FILE | Stage & cooldown bookmark |


## Work flow

+---------------------+
|   systemd timer    |
+----------+----------+
           |
           v
+----------+----------+
| overlay-auto-update |
+----------+----------+
           |
           v
 +--------------------+
 |   STAGE CHECK      |
 +----+----------+----+
      |          |
      v          v

[Overlay ON]   [Overlay OFF]
  STAGE 0        STAGE 1
   |               |
   v               v
Disable          apt upgrade
Overlay              |
   |                  v
   +--------- reboot -----------+
                                  |
                                  v
                            STAGE 2
                                  |
                                  v
                          Restore Overlay
                                  |
                                  v
                                reboot
                                  |
                                  v
                         Normal protected mode

