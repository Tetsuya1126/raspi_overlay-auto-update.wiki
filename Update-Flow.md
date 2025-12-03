# Update Flow

## 2-Stage Design

STAGE 0 -> Overlay OFF preparation  
STAGE 1 -> RW mode + apt upgrade  
STAGE 2 -> Overlay recovery  

Each stage forces a reboot to guarantee atomic state transition.

---

## Cooldown Logic

If the last update completion time is newer than COOLDOWN threshold:

- Update task is skipped
- No overlay state change occurs
