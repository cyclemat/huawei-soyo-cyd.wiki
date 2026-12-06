# Diagnostics and troubleshooting

The USB serial of the CYD belongs to the Soyo bus, so there is no serial output. Troubleshooting runs over the network.

## Diagnostics page

Web interface → **Device → Diagnostics** (address `http://<IP>/diag`).

| Area | Content |
| --- | --- |
| **Huawei CAN** | driver state, per Huawei its address and "answering / no data", the reason in plain text when something is missing |
| **Counters** | frames received, frames with a foreign ID including the last ID, rejected transmissions, bus-off restarts, error counters TEC / REC, lost frames |
| **Events** | everything since start: mode, missing reading, Wi-Fi, CAN lost with reason. Kept in RAM, also without an SD card |
| **CAN capture** | on request the next 64 frames, sent (TX) and received (RX), 10 s at most |
| **Download report** | everything together as a text file `huawei-soyo-diagnose.txt`, without passwords |

Please attach the report including a capture when asking a question or reporting a bug.

### Reading the counters

| Display | Meaning |
| --- | --- |
| "has never answered", frames stay at 0 | wiring: swap CTX and CRX, check CANH/CANL, is the Huawei on mains? |
| bus-off restarts keep counting, TEC above 96 | nobody acknowledges the transmissions: termination, ground, transceiver |
| "foreign ID" keeps counting, the Huawei still answers | harmless. The Huawei sends status messages of its own |
| "foreign ID" like 0x1082407F and a Huawei is missing | that Huawei sits at address 2: check count or addresses |
| "arbitration lost" keeps counting, error counters stay at 0 | normal when two nodes transmit |

## Log on microSD card

With a card (FAT32) inserted, the CYD writes one line every 10 s and all events to `/logs/log-NNNNN.csv`. The files can be downloaded in the web interface under *Log files*. The log survives restarts and is the better source for faults that only happen occasionally.

- **On and off:** web interface → *Display and log* → *Log to SD card* (on by default). A card inserted later is detected within 30 s, no restart needed.
- **Files:** 1 MB each at most, then the next one starts. Every start also begins a new file. When less than 8 MB are free, the oldest files are deleted. The card is only written every 10 s, so the last few seconds before pulling the power are missing.
- **Format:** semicolon-separated, opens directly in Excel or LibreOffice. The time comes from the internet (NTP); until it is known, the *Time* column shows "-" and only the uptime in seconds.

| Column | Content |
| --- | --- |
| Time, Uptime_s | date and time, seconds since start |
| Type | `STATUS` (every 10 s) or `EVENT` |
| Mode | zero export, charge only, off |
| Grid_W | grid reading, + = import, − = export, empty = no valid value |
| Soyo_set_W, Soyo_actual_W | setpoint sent to the Soyo, measured feed-in (sum of the Shellys in front of the Soyos, only if configured) |
| Huawei_set_W, Huawei_DC_W, Huawei_AC_W | setpoint sent to the Huawei, output and input power according to CAN |
| Target_W | grid target setting |
| Text | for events the text, e.g. "Start v0.3.6 – power on", "No grid reading: Shelly does not respond" |

**Start reason:** the first line of every file says why the device started: *power on* (also pulling the power and flashing via USB), *reset button*, *restart by firmware*, *crash*, *brownout*, *Watchdog*.

## Device hangs (display does not respond)

Since 0.3.5 a **hang watchdog** watches the main loop (control, display, web interface). It runs on the second CPU core. If the main loop makes no progress for more than 30 s, it restarts the device and first remembers where the main loop and the SD log were. After the restart the log and *Events* show:

```
Hang restart: main loop stuck over 30 s at LVGL (Touch, Zeichnen/draw) (after 5123 s uptime), SD task at wartet/idle for 2 s
```

Even without a hang, the third line of the diagnostics report shows where both are right now and for how long.

**When it hangs:**

1. **Do not pull the power right away.** First check whether the web interface still answers. If it does, download the diagnostics report.
2. **Wait at least 1 min.** If the device restarts by itself, the watchdog has recorded the spot. Pulling the power erases it.
3. Then attach the newest log file and the report to an issue.

If the device does not restart after 1 min either, something is stuck that the watchdog does not cover. That is an important clue too; please mention it in the issue.

Touch calibration is excluded because it waits for taps as long as needed. A busy or stuck SD card no longer holds up the control: if the log cannot reach the card quickly enough it drops the line, and the log then shows "… log lines dropped (card was busy)".

## Common problems

| Display | Cause and fix |
| --- | --- |
| "no reading" / "Shelly does not respond" | check the IP, look at the Wi-Fi signal under *Live* (worse than about −75 dBm is too weak) |
| "Shelly requires a password" | turn off authentication on the Shelly |
| "unknown Shelly format" | model not supported, use a reading via MQTT |
| "CAN" red | open the diagnostics page, see the table above |
| "CAN" was green and turns red | Diagnostics → events: the reason is listed there |
| temperature shows "-" | the Huawei reports no readable value. Charging still works; please send a report with a capture |
| "No Huawei configured" / "Charge voltage or max. current missing" | fill in web interface → Huawei |
| Soyo does not feed in | swap A and B, check limiter mode, RX on P1 not connected? |
| grid import shows as negative | turn on *Invert sign* |
| device sits in the setup Wi-Fi (4.3.2.1) | the home Wi-Fi was not reachable at start. Disconnect your phone from the setup Wi-Fi; the device retries every 30 s and restarts by itself |
| flashing aborts | unplug the RS485 converter from P1, hold BOOT and press RESET |

## Known quirks

- **R4850G2:** when idle, the output sensor reports about −29 °C. The higher value of output and inlet is therefore shown.
- At power-up, boot messages briefly run over the Soyo bus. The Soyos discard them.
