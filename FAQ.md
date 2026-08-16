# FAQ

**What IP does a fresh encoder have, and how do I reach it?**
The factory / hard-wired IP is **10.10.10.10**. Force it by setting **switch 2 = ON** and power-cycling, put your PC on the `10.10.10.x` range, and `ping 10.10.10.10` to confirm. See [[Encoder Setup]].

**I changed the IP but nothing happened.**
A new IP only activates **after a power cycle**, and only when **switch 2 = OFF**. Cycle the power and check the switch — a switch left ON forces 10.10.10.10 regardless of what you programmed.

**Which port does posi3 talk to?**
**TCP port 6000**, which carries both the live position stream and the `set` / `read` / `Run!` commands on one socket. (Modbus is on 502 and UDP polling on 5000 — posi3 uses neither.)

**Why won't the encoder accept my preset a second time?**
The firmware refuses an **identical consecutive Preset** to protect flash life. Change the value, or let posi3's two-cycle path handle it. See [[Preset and Offset]].

**Preset or Offset — which do I use to zero the scenery?**
**Preset.** Park the scenery, set the Preset to the value you want reported there, and the encoder computes and stores the Offset for you. Direct Offset writes are only for restoring a *saved* offset into a replacement encoder without re-homing.

**How fast is it — can I trust it for tight real-time moves?**
The internal sensor updates about every 2 ms, but POSITAL only quotes ~10 ms end-to-end over **UDP**, and explicitly does **not** guarantee real-time over TCP/IP on a busy network. Give it a quiet, dedicated network segment. posi3's own added latency is tiny — parse-to-send is well under the encoder's own cycle.

**How many things can connect to the encoder at once?**
Only a few TCP clients — the manual gives no hard number, so treat it as "keep it minimal." A leftover Java applet, a Modbus master, or an old `d3driver.exe` still running somewhere can be holding a slot. For a redundant rig, fan out to several disguise servers from **one** posi3 connection rather than opening several — see [[Disguise Setup]].

**The old Java web page won't load.**
Java 7 certificate/security lockdowns. You *can* fight it with the Exception Site List or a `java.policy` edit — or just use posi3's **Encoder Config**, which is exactly why it exists. See [[Encoder Configuration]].

**What do the LEDs tell me?**
Green **PWR** = powered, green **Link1** = Ethernet link up, yellow **Rx1** = traffic. No link light points at cabling or the switch before you look at IPs. See [[Encoder Setup]].

**Do existing disguise projects need changing?**
No. posi3 sends the byte-for-byte same packet as the 2016 driver (`<devid>:<pos>,<vel>;\n`), and that contract is pinned by a test. See [[Disguise Setup]].

**Is this a drop-in for an older encoder?**
The OCD-EM is a 1:1 replacement for the older OCD-ETA1B series.
