# Getting Started

## Two ways to run it

**As a desktop app.** A window plus a tray icon. The window is a view onto the app's own web UI, so it is the same interface either way.

```bash
npm start
```

**Headless.** No Electron, no window — for a show server administered from a laptop's browser:

```bash
node bin/posi3.js --port 8710
```

Either way the UI is at **http://127.0.0.1:8710**.

## Reaching it from another computer

The UI is **loopback-only by default** — requests from the machine itself are always allowed, with no password. These screens can write the encoder's flash memory and change a device's IP address, so reaching them from another computer is opt-in:

1. Widen the bind (Settings → Web interface, or `--bind 0.0.0.0` on the command line).
2. Set a **password** in Settings → Web interface. A browser signs in once and keeps a session; scripts can send the password as a Bearer token.

```bash
node bin/posi3.js --bind 0.0.0.0 --port 8710       # reachable on the network
node bin/posi3.js --bind 0.0.0.0 --token <secret>  # or gate it with a URL token
```

Leaving the password empty is allowed and deliberate — a closed show LAN shared by the crew during a get-in — but it is never the default; it takes both widening the bind *and* choosing no password.

---

## Try it without hardware

You do not need an encoder to see posi3 work. In four terminals:

```bash
npm run mock  -- --port 6000 --cycle 10 --motion sine --span 400000   # a simulated encoder
npm run sink  -- --port 6001                                          # a disguise stand-in
npm run headless -- --port 8710                                       # the bridge + UI
open http://127.0.0.1:8710
```

Then add a connection pointing at `127.0.0.1:6000`, with disguise at `127.0.0.1:6001`.

The simulator can reproduce the failures that broke the old driver:

```bash
npm run mock -- --cycle 2 --coalesce 4 --split   # 4 records per write, split mid-number
npm run mock -- --drop-after 500                 # kills the connection
npm run mock -- --stall-after 200                # holds the socket open, stops sending
npm run mock -- --wrap-soon --rpm 60             # rolls over 33 554 432 within seconds
```

---

## The screens

| Screen | What it is for |
|---|---|
| **Dashboard** | Every encoder at a glance: packets/s to disguise, position, angle, revolutions, rate in/out, latency, faults, and a 12-second position trace. The one to leave open during a show. |
| **Connections** | One row per encoder. Start/stop, per-socket network interface, duplicate device-ID warnings. |
| **Detail** | Dial, live readouts, app latency, **Zero / Preset / Offset** (see [[Preset and Offset]]), velocity and coalescing policy. |
| **Encoder Config** | Every encoder variable over TCP, with flash-write guards (see [[Encoder Configuration]]). Replaces the Java applet. |
| **Disguise Mapping** | Computes `min_input` / `max_input` for the disguise axis; *Capture current* records live endpoints (see [[Disguise Setup]]). |
| **Log** | Filterable console with a raw-command entry. |
| **Settings** | Refresh rate, auto-start, launch at login, web access, profile import/export (`*.posi3`), venue notes. |

## Bring-up at a venue

1. Put the server's NIC in the encoder's subnet, then `ping 10.10.10.10` (see [[Encoder Setup]]).
2. Add the connection and press **Start**. Expect **STREAMING** and a moving dial.
3. **Aim at the UDP sink first**, not at disguise. If packets arrive there, the bridge is proven and anything still wrong is on the disguise side.
4. Point it at disguise, match the Navigator driver port and the Axis id, and engage the receiver (see [[Disguise Setup]]).
