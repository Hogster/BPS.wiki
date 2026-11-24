*Receiver Calibration → Receiver placement → Analyze* shows how precisely BPS can position someone on each floor, and where one or two more receivers would help most. Nothing is changed.

![Receiver placement: heat map of the expected position error, receivers as blue dots and two suggested spots as stars](https://raw.githubusercontent.com/Hogster/BPS/main/img/screenshots/receiver-placement.png)

*Example from a real house: green near the receivers, red where BPS can't pin people down; the stars are the two best spots for a new receiver.*


- **Heat map.** The expected position error: green is good, red is poor. It combines distance to the receivers, how many are in range, and whether they surround the spot. Three receivers in a row on one side give a poor fix even when they are close.
- **Stars.** The best spots for a new receiver, ranked by how much they lower the error *where people actually spend time*. A star can land somewhere impractical, such as a balcony inside a zone; use the nearest wall with power.
- **Zone table.** Per zone: the error, the receivers within 6 m, the time spent there, and short visits (zone jumps that came straight back, which is what imprecision looks like in daily use).

The noise model is fitted on your own receiver calibration, so run that first for wall-aware results. Time per zone comes from the recorder, or from BPS's own statistics when the recorder excludes the BPS sensors. Re-run after moving or adding a receiver and recalibrating.
