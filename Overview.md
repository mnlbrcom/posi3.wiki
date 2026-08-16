# posi3

**Bridges POSITAL IXARC rotary encoders to disguise (d3) media servers.**

A rotary encoder on a piece of set — a revolve, a tracking portal, a winch — reports its angle over TCP. posi3 reads that stream and forwards the position to disguise as UDP, so a screen or projection can follow the physical movement live.

It replaces two things:

- **`d3driver.exe` (2016)**, which needed one `cmd.exe` window per encoder, left open for the whole show. posi3 runs every encoder from one place.
- **The encoder's Java configuration applet**, which needs JRE 7 and Internet Explorer and is effectively dead on current Windows. posi3 configures the encoder over plain TCP.

The packet format sent to disguise is byte-for-byte identical to the old driver (`<devid>:<pos>,<vel>;\n`), so existing disguise projects keep working with no changes.

---

## This wiki

| Page | What's on it |
|---|---|
| [[Getting Started]] | Install and run posi3, on the desktop or headless; try it with no hardware. |
| [[Encoder Setup]] | The physical encoder: wiring, LEDs, the cap switches, and getting it on the network. |
| [[Preset and Offset]] | Zeroing the scenery — what Preset and Offset actually do, and the flash quirk. |
| [[Encoder Configuration]] | Every encoder variable posi3 can read and write, and what each one means. |
| [[Disguise Setup]] | The disguise side: Position Receiver, Navigator driver, Axis, and fan-out to several servers. |
| [[FAQ]] | The questions that come up on site. |
| [[Troubleshooting]] | Symptom → likely cause → fix. |

> The encoder facts here are synthesised from the POSITAL *IXARC OCD-EM User Manual* (v1.6, 2016), the datasheet, and the preset/offset reference. Where the manuals and posi3's own behaviour differ, the page says so.

## The encoder in one line

POSITAL IXARC **OCD-EM00B-1213-C100-PRM** — 13-bit singleturn (8192 steps/rev) × 12-bit multiturn (4096 revolutions) = **25 bit, 33 554 432 counts**. Factory IP **10.10.10.10**, data and commands share **TCP port 6000**.
