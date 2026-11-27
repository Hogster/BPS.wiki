How far off is BPS in your house, in metres? And would a second method do better? From 0.4.0b1, BPS can answer both, if you show it where your devices really are.

## Truth marks: "it's actually here"
1. On the **Map & Setup** tab, find the device in the legend and press **📍** next to it.
2. Click on the map where the device **really** is.
3. Leave it there, still, for **45 seconds**. The Accuracy card shows *Measuring …: 32 s left, 18 readings. Keep it still.*

During those 45 seconds BPS records every position it calculates for that device. Afterwards it knows how far off it was, method by method.

**How many?** One mark says little: the error depends on where you stand. Aim for **5–8 marks** in different rooms, on every floor, preferably also in corners and far from receivers. The card shows the **median** over all marks. Delete a bad mark (you moved, wrong spot) with its ×.

Every finished mark also becomes a **fingerprint reference** (see below): BPS learns what the receivers hear at that spot, so the marks make the fingerprint better, not just measure it.

## The Accuracy card
*Receiver Calibration → Accuracy*

| Row | What it means |
|---|---|
| **Trilateration** | The classic method: each receiver's distance is a circle, the device is where the circles meet. |
| **Fingerprint** | The fingerprint position alone. |
| **25 %, 50 %, 75 % …** | Mixes of the two. 25 % = mostly trilateration, nudged by the fingerprint. |

*Typical error* is the median over your marks; lower is better. The best row is highlighted, with a button **Use 25 % fingerprint** (or whichever won). **Use trilateration only** turns the fingerprint off again. *In use:* shows the current choice.

## Fingerprint positioning
Trilateration trusts the distances. A wall, a fridge or a person between a receiver and your phone makes that receiver read too far, and the position is pulled away.

The fingerprint looks at the problem the other way round. Your receivers send a beacon that the other receivers hear (that is what [auto-calibration](Receiver-placement) measures). So BPS knows, for every receiver, what that spot "sounds" like: Kitchen hears it at 4 m, Hall at 7 m, Bedroom not at all. Your phone's pattern right now is compared with those, and the phone is placed between the spots it sounds most like. The wall that makes Kitchen read your phone too far also makes Kitchen read the receiver behind that wall too far, so it cancels out.

- **It needs** receivers that send the auto-calibration iBeacon (ESPHome receivers, see [Hardware](Hardware)) and **Auto calibration** on for a few minutes. *Fingerprint references: 10* on the card tells you how many spots it knows; your truth marks add more.
- **It learns** how much stronger or weaker each phone or watch sends than the receivers' beacons, by itself.
- **It is off by default.** It is still calculated in the background, so the Accuracy card can compare it before you decide.
- **It is only a nudge.** When the phone's pattern doesn't look like any known spot, the fingerprint counts for less, or not at all.

> **What to expect.** The fingerprint is strongest near receivers and marked spots, and weakest in the middle of a big room far from both. That's why a *mix* usually wins over the fingerprint alone. In our test house, 25 % fingerprint gave the same typical error as trilateration but a noticeably calmer dot. Your house may differ; that is what the marks are for.

Fingerprint positioning and truth marks are adapted from [Sextant](https://github.com/davidcoulson/sextant) by David Coulson (MIT).
