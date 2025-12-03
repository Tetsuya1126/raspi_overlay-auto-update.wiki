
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
systemd timer
      |
      v
overlay-auto-update
      |
      v
get_last_stage
get_overlay_status
      |
      v
Cooldown check (STAGE=2 && DONE_AT exists?)
      |
      v
Stage check (STAGE <2 ?)
      |
      +-----------------------------+
      |                             |
     Yes                           No (STAGE>=2)
      |                             |
      v                             v
Overlay check                   Overlay OFF?
(OVERLAY_ON?)                     |
  |                                |
  +-----------+                    +-------+
  |           |                    |       |
 Yes         No                   Yes     No
  |           |                    |       |
  v           v                    v       v
disable    set_stage 1        record_done  cleanup
overlay    apt upgrade        restore
set_stage0 set_stage 2        overlay
reboot     reboot              reboot
                                |
                                v
                        Normal protected mode
