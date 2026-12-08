# Nagios Plugins and Soft vs Hard States

## 1. Nagios Plugins

A **Nagios plugin** is a standalone executable (compiled C binary from `nagios-plugins`, or a Bash/Python script) that performs a single check and returns:
1. A **one-line text output** to STDOUT (plus optional `| performance_data`).
2. A **standard exit status code** (`0`, `1`, `2`, or `3`).

### Standard Plugin Exit Codes (Crucial for Exams & Viva)

| Exit Code | Status | Meaning |
| :---: | :--- | :--- |
| `0` | **OK** | Resource/service is working normally. |
| `1` | **WARNING** | Threshold breached (attention needed, e.g., disk > 80%). |
| `2` | **CRITICAL** | Service down or severe threshold breached (e.g., HTTP 500, disk > 95%). |
| `3` | **UNKNOWN** | Invalid arguments, timeout, or plugin could not determine state. |

### Example Plugin Output Format
```text
DISK OK - free space: / 18420 MB (72% inode=91%);| /=7120MB;20480;23040;0;25600
```
Everything before `|` is human-readable status; everything after `|` is performance data for graphing.

---

## 2. Soft and Hard States

Suppose a website drops one packet due to a 2-second network blip. Alerting engineers immediately on a single transient blip causes **false alarms**. Nagios prevents this using **Soft** and **Hard** states.

### Key Timing Directives
- `check_interval`: Normal wait time between checks when everything is OK (e.g., `5` minutes).
- `retry_interval`: Shorter wait time between retries after a problem is detected (e.g., `1` minute).
- `max_check_attempts`: Number of consecutive checks before confirming a real failure (e.g., `3`).

### How State Transitions Work

```mermaid
stateDiagram-v2
    [*] --> OK_HARD: Initial State (0)
    OK_HARD --> NON_OK_SOFT: Check 1 fails (Attempt 1/3)
    NON_OK_SOFT --> OK_HARD: Retry passes (Recovered)
    NON_OK_SOFT --> NON_OK_SOFT: Retry 2 fails (Attempt 2/3)
    NON_OK_SOFT --> NON_OK_HARD: Retry 3 fails (Attempt 3/3) -> SEND ALERT
    NON_OK_HARD --> OK_HARD: Recovery Check passes -> SEND RECOVERY ALERT
```

### Soft State
- Entered when a host/service changes from `OK` to `WARNING`/`CRITICAL` (or `DOWN`), **before** reaching `max_check_attempts`.
- Nagios re-checks at the faster `retry_interval`.
- **Notifications are NOT sent** during Soft states (only event handlers can run if configured).

### Hard State
- Entered when:
  1. A service/host fails `max_check_attempts` consecutive times (e.g., 3/3 CRITICAL -> `HARD CRITICAL`).
  2. A service/host recovers back to `OK` (`HARD OK`).
- **Notifications ARE sent** only when entering a Hard state!

---

## Important Exam Points

1. Memorize the 4 Nagios exit codes: **0 = OK, 1 = WARNING, 2 = CRITICAL, 3 = UNKNOWN**.
2. **Soft State:** Transient failure while attempt count `< max_check_attempts`; no alert email/notification sent.
3. **Hard State:** Confirmed failure after `max_check_attempts` retries (or recovery to OK); triggers notifications.
