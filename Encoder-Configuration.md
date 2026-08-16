# Encoder Configuration

posi3's **Encoder Config** screen reads and writes every encoder variable over plain TCP. It replaces the encoder's built-in Java web applet (JRE 7 + Internet Explorer), which is effectively dead on current Windows.

## The command channel

Everything happens over the **ASCII protocol on TCP port 6000** — the same socket that carries the live position stream, which is why replies arrive interleaved with position samples and posi3 classifies every line.

Commands are case-sensitive and terminated by Enter:

| Command | Does |
|---|---|
| `Run!` | Send one position value now, regardless of the time mode. |
| `set <Variable>=<Value>` | Write a parameter. The encoder **echoes `<Variable>=<Value>`** on success — that echo is how posi3 confirms the write (see [[Preset and Offset]] on flash safety). |
| `read <Variable>` | Return `<Variable>=<Value>`. |

`ERROR:` means a bad command or value; `WARNING:` means accepted but risky.

> **Two command dialects exist.** The manual documents `set <Variable>=<Value>`; a later POSITAL note documents the bare `Variable=Value`. posi3 tries the first and falls back to the second on an explicit refusal, so it works either way without you having to know which firmware you have.

## The variables

| Variable | What it does |
|---|---|
| **CountingDir** | Direction that increases the value. **CW = 0** (default), **CCW = 1**. (Or leave it and invert in disguise's axis mapping instead.) |
| **Preset / Offset** | Datum control — see [[Preset and Offset]]. |
| **UsedScopeOfPhysRes** | How much of the physical resolution is used for the chosen span. Default = full 33 554 432. ⚠️ If it is **not an integer division** of the total, the value jumps to zero at the physical zero point and the encoder issues a `WARNING:`. |
| **TotalScaledRes** | The scaled count spread over that scope — lets you rescale counts-per-rev / total range. Default = 33 554 432. |
| **CycleTime** | Interval for cyclic mode, 1 … 999 999 ms. |
| **TimeMode** | **Polled** — replies only to `Run!`. **Cyclic** — sends every CycleTime. **Change-of-state (COS)** — sends only when position or velocity changes (checked every 5 ms). |
| **OutputMode** | Any combination of Position / Velocity / Timestamp. |
| **OutputType** | **ASCII** (`POSITION=<p> VELOCITY=<v> TIMESTAMP=<t>`), **ASCII_SHORT** (`<p> <v> <t>`, space-separated), or **BINARY** (raw 32-bit). |
| **IP / NetMask / Gateway** | Network settings — see [[Encoder Setup]]. |
| **AutoArpCacheUpdate** | For hot-plug-swap / redundant rigs; `1` = on, `0` = off (default). |
| **Verbose** | Tracer verbosity: 0 = errors only, 1 = + warnings, 2 = + clues. |

## Flash and power

Most `set` writes go to flash (rated ~100 000 cycles). posi3 rate-limits writes and confirms each on the encoder's echo. **Do not power the encoder off until posi3 confirms a write** — an interrupted flash write can corrupt the device. See [[Preset and Offset]] for the full flash-safety story and the duplicate-value quirk.

## Resolution scaling, in plain terms

The default of 33 554 432 counts over 4096 turns is 8192 counts per revolution. If you change `UsedScopeOfPhysRes` / `TotalScaledRes` to rescale, keep the scope an **integer division** of 33 554 432, or the count will glitch to zero once per the physical zero crossing. For most shows you leave these at default and do the range mapping on the disguise side — see [[Disguise Setup]].
