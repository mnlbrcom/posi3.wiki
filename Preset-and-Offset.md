# Preset and Offset

This is the part most likely to confuse on site — and POSITAL's own manual is internally inconsistent about it, so read this before you zero anything.

## The model

```
Reported position = Physical position + Offset
Offset            = Preset − Physical position   (computed when you set a Preset)
```

- **Physical position** — the raw count off the optical disk (0 … 33 554 432).
- **Preset** — the value you *want the encoder to report at the shaft's current position*. This is the operator-facing "set my datum here" control.
- **Offset** — the internal correction the encoder computes and stores so the output matches your preset. It is normally a *result*, not something you type.

## Preset vs Offset

| | **Preset** | **Offset** |
|---|---|---|
| What you supply | The output value you want **at the current shaft position** | The raw correction delta directly |
| Use it for | **Homing / zeroing** in the field | **Restoring a known, saved offset** to a replacement encoder without re-homing |
| Relationship | Setting Preset *computes* the Offset | Offset is what Preset computed; it can also be written directly |

> **POSITAL's manual contradicts itself here.** One FAQ says "you can set only the Preset; the offset is only the result," while the variable reference makes Offset directly writable. The practical resolution: **use Preset for homing** (it accounts for the shaft position for you and avoids arithmetic mistakes); use a **direct Offset write only** to clone a saved offset into a swapped-in encoder.

## Zeroing the scenery

Park the scenery at the datum, then set **Preset = 0** (or any value you want reported there). The encoder computes the offset, saves it to flash, and adds it to every position from then on.

**To home to a non-zero target** (e.g. mid-scale so the count never wraps through zero during the show):

1. Set a Preset so the offset becomes zero.
2. Rotate the shaft to the physical count you want as the datum.
3. Set the Preset to the value you want reported there.

## The "same Preset twice" quirk

Every Preset write goes to flash (rated ~100 000 cycles). To protect flash life, **the firmware refuses to store the same Preset value two times in a row** — so re-zeroing to a value that is already set is silently ignored.

**posi3 handles this for you.** It knows the rule and offers a two-cycle path (write a neighbouring value, then the value you want) rather than appearing to work while nothing happened. If you always want a "0" datum, the underlying trick is to alternate `0, 1, 0, 1, …` so each write differs from the last.

## How posi3 exposes this

- On the **Detail** screen, **Zero / Preset / Offset** live together in their own **Critical flash memory actions** section, set apart because each one writes flash.
- **posi3 confirms every flash write on the encoder's echo of the value** — the device echoes back what it stored, usually within a second, and that is the confirmation. (posi3 does *not* rely on the encoder's `Parameters successfully written!` broadcast, which proved unreliable — some accepted writes never announce it.) A write the device refuses echoes the *old* value, and posi3 reports that rather than claiming success.
- **Never power the encoder off mid-write.** Wait for posi3 to confirm the write before pulling power; a write interrupted in flash can corrupt the encoder.

See also [[Encoder Configuration]] for the other flash parameters.
