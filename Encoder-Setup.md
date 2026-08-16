# Encoder Setup

The physical encoder, its wiring, and getting it onto the network so posi3 can reach it.

> Facts on this page are from the POSITAL *IXARC OCD-EM User Manual* (v1.6), the datasheet, and this unit's nameplate.

## The unit

**POSITAL IXARC OCD-EM00B-1213-C100-PRM.** Reading the model code:

- **OCD** — OPTOCODE, the optical absolute-encoder series.
- **EM** — the Ethernet / multiprotocol interface variant (a 1:1 replacement for the older OCD-ETA1B).
- **1213** — resolution: **12-bit multiturn + 13-bit singleturn** → 4096 revolutions × 8192 steps/rev = **33 554 432 counts** (25 bit).

The remaining segments (`00B`, `C100`, `PRM`) encode housing, flange, shaft and connector options; the full ordering-code key is not in the manuals, so don't read meaning into them.

**From the nameplate**, useful on site: supply **10–30 VDC**, this unit's **MAC 00:0E:CF:04:7B:3B** (handy for spotting it on the network), temperature 0–60 °C, CE + UL listed. The multiturn count is **mechanical (geared), so there is no battery** to fail.

## Power and Ethernet — two M12 connectors

| Connector | Type | Pins |
|---|---|---|
| **Power** | M12, 5-pin, A-coded, male | 1 & 2 = +V (10–30 VDC), 3 & 4 = 0 V, 5 = PE |
| **Ethernet** | M12, 4-pin, D-coded, female | 1 = Tx+, 2 = Rx+, 3 = Tx−, 4 = Rx− |

Current draw is ≤ 100 mA at 24 V (≤ 2.5 W); power-up takes under a second. A **direct PC-to-encoder link uses a normal "straight" cable** — the device handles the crossover internally.

## The LEDs

On the encoder face, next to the ports:

| LED | Colour | Lit means |
|---|---|---|
| **PWR** | Green | Powered |
| **Link1** | Green | Ethernet link established |
| **Rx1** | Yellow | Traffic flowing |

No **Link1** means a cabling or switch problem — sort that out before you even look at IP addresses.

## The switches in the connection cap

Inside the cap are two hex rotary switches and two DIP switches. On this model **only switch 2 matters** — the rotary switches and switch 1 are unused, so leave them alone. There is no switch that sets a baud rate, node address or protocol; those are all software parameters (see [[Encoder Configuration]]).

**Switch 2 selects where the IP address comes from:**

| Switch 2 | Effect |
|---|---|
| **OFF** | Use the **programmable** IP you stored in the encoder. |
| **ON** | Force the **hard-wired factory IP `10.10.10.10`**, ignoring whatever is stored. |

> This is the single most common reason a changed IP "does nothing": if switch 2 is **ON**, the encoder answers on 10.10.10.10 no matter what you programmed.

---

## Network setup

### Change the IP and make it stick

1. Set switch 2 to **OFF** (programmable mode).
2. Write the new address — in posi3's **Encoder Config** screen, or as the command `set IP=a.b.c.d` (also `set NetMask=…`, `set Gateway=…`).
3. **Power-cycle the encoder.** A new IP only activates after a fresh power-up with switch 2 off.
4. Keep the encoder and the server in the **same subnet**, or set a working **Gateway**.

### Recover a lost or unknown IP

1. Set switch 2 to **ON** and power-cycle → the encoder is now at **10.10.10.10**.
2. Put your PC on the `10.10.10.x` range and confirm with `ping 10.10.10.10`.
3. Read or rewrite the software IP (`read IP`, `set IP=…`).
4. Set switch 2 back to **OFF** and power-cycle to run on the software IP again.

### A note on protocols and ports

The nameplate headlines "Ethernet Modbus/TCP", but the device is multi-protocol: Modbus/TCP on port 502, UDP on port 5000, and a **plain-text ASCII protocol on TCP port 6000**. **posi3 uses the ASCII protocol on port 6000** — the same one socket carries both the live position stream and the `set` / `read` / `Run!` commands. It does not use Modbus.

Next: [[Encoder Configuration]] for the variables, or [[Preset and Offset]] for zeroing.
