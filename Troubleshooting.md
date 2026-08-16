# Troubleshooting

Work top-down: power and link first, then network, then the data stream, then disguise.

## The encoder

| Symptom | Likely cause | Fix |
|---|---|---|
| **No PWR LED** | Power wiring or supply out of range | Verify 10–30 VDC on the 5-pin A-coded connector (pins 1/2 = +V, 3/4 = 0 V, 5 = PE). |
| **No Link1 LED** | Ethernet cabling, wrong M12 port, dead switch | Check the 4-pin D-coded Ethernet M12; a direct link uses a straight cable. |
| Link up but **can't ping** the encoder | PC not on the encoder's subnet, or unknown IP | If the IP is unknown, set **switch 2 = ON**, power-cycle, and reach it at **10.10.10.10** from a `10.10.10.x` PC. |
| Set a new IP, **still answers on the old one** | Not power-cycled, or switch 2 = ON forcing 10.10.10.10 | Set **switch 2 = OFF** and power-cycle. |
| **Preset rejected / ignored** | Same Preset value as last time (flash protection) | Send a different value, or use posi3's two-cycle path. See [[Preset and Offset]]. |
| Value **jumps to zero once per revolution** | `UsedScopeOfPhysRes` isn't an integer division of 33 554 432 (a `WARNING:` was issued) | Choose a scope that divides 33 554 432 evenly, or leave it at default. See [[Encoder Configuration]]. |
| Value **counts the wrong way** | CountingDir | Set `CountingDir` CW(0)/CCW(1), or invert in disguise's axis instead. |
| A setting is **lost after power-off** | Powered off before the flash write finished | Wait for posi3 to confirm the write before removing power. |
| A **second app can't connect** or behaves oddly | Too many concurrent TCP clients on port 6000 | Close the Java applet and any other clients; keep posi3 the sole reader. |

## The posi3 side

| Symptom | Likely cause | Fix |
|---|---|---|
| **Position never updates** in posi3 | Encoder TimeMode is Polled (waits for `Run!`), or COS with a static shaft | Set **Cyclic** with a CycleTime, or press **Run!**. See [[Encoder Configuration]]. |
| **Garbled / unparseable stream** | OutputType / OutputMode mismatch | Confirm OutputType (ASCII vs ASCII_SHORT vs Binary) and OutputMode match what posi3 expects. |
| Connection shows **not streaming** | Wrong host/port, encoder unreachable, or a slot taken | `ping` the encoder; confirm port 6000; close other clients. |
| **Can't reach the web UI from another computer** | Loopback-only bind, or (macOS 15+) Local Network access declined | Widen the bind and set a password in Settings → Web interface; on macOS grant Local Network access. See [[Getting Started]]. |

## disguise

| Symptom | Likely cause | Fix |
|---|---|---|
| posi3 streams, but **disguise doesn't move** | Wrong Navigator port, wrong Axis id, or receiver not engaged | Match the driver **port** to the connection's destination port, set the Axis **id** to the device ID, and **engage** the receiver. See [[Disguise Setup]]. |
| Can't tell if the fault is posi3 or disguise | — | Point the connection at the **UDP sink** (`npm run sink`) first. Packets there prove the bridge; the fault is then on the disguise side. |
| Movement is **laggy / jittery** on a remote machine | TCP over a busy network; disguise isn't real-time-guaranteed | Use a quiet, dedicated network segment; accept a ~10 ms floor; for hot-swap rigs set `AutoArpCacheUpdate=1`. |

## First-run warnings (unsigned builds)

- **Windows** — SmartScreen: *More info → Run anyway*. The Defender firewall prompt appears too; **tick both Private and Public**, because a show LAN is usually classified as Public.
- **macOS** — a downloaded copy is quarantined and reports *"posi3 is damaged"* (misleading): System Settings → Privacy & Security → **Open Anyway**, or `xattr -dr com.apple.quarantine /Applications/posi3.app`. Copying over the LAN or a USB stick avoids quarantine entirely.
- **macOS 15+** prompts for **Local Network** access on the first connection. If declined, every connection fails instantly with no obvious cause.
