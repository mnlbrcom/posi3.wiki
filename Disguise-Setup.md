# Disguise Setup

posi3 sends disguise the encoder's **raw position** as UDP, in the exact format the old `d3driver.exe` used: `<devid>:<pos>,<vel>;\n`. disguise does the scaling, through a ScreenPositionAxis. Existing projects keep working unchanged.

## Wiring it up in disguise

1. Create the object to drive (e.g. `surface 1`).
2. Create a **Position Receiver**.
3. Inside it, create a driver → **Navigator driver**.
4. Set its **port** to this connection's destination port. *disguise defaults this to 8000; the reference project uses 6000 — match whatever posi3's connection sends to.*
5. Create an **Axis**: `id` = the device ID, `object` = the target, `property` = an expression such as `offset.x`.
6. **Engage** the position receiver.

> Prove the bridge before you involve disguise: point the connection at the **UDP sink** (`npm run sink`) first. If packets arrive there, posi3 is doing its job and anything still wrong is on the disguise side.

## One encoder, several disguise servers

A redundant rig — director, understudy, actors — needs the same tracking data on every machine that might take over. **Add destinations to the connection** rather than duplicating the connection: the fan-out happens on the UDP side of a single link, so the encoder still sees just one TCP client. (The encoder tolerates only a few simultaneous TCP clients, so this matters.)

## Why velocity is sent as 0

The original driver did `vel = 0; // ignore velocity`, leaving disguise to derive velocity from position via the axis `velocitycalcmode`. That remains posi3's default so existing shows are unchanged. *From encoder* and *Derived* are available per connection if you want the encoder's own velocity instead.

## Mapping a range — the Disguise Mapping screen

The **Disguise Mapping** screen computes the `min_input` / `max_input` the disguise axis needs from the physical travel:

- It shows the **span** in steps, the **rotation** in revolutions and degrees, and the resolution as **"Per turn — N % of range"**: how much of the output one encoder turn moves (one turn ÷ total turns of travel). That reads at a glance and agrees with the rotation figure — no scientific notation.
- **Capture current** records the live endpoints: drive the scenery to each limit and capture, and posi3 fills in the min/max for you.

Transcribe the resulting values into the disguise axis. See [[Encoder Configuration]] if you would rather rescale on the encoder instead of in disguise (usually you don't need to).
