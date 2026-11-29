# Pi 5 - 5V Power Flow

!!! warning "Disclaimer"
    This page was produced through reverse engineering by a completely untrained
    hobbyist with a multimeter and more curiosity than qualifications. It is not
    based on official schematics, manufacturer documentation, or any formal
    electronics education. Treat everything here as "best guess" — it may be
    wrong, incomplete, or misleading.

This page shows how 5V gets from the USB-C input to the rest of the board.
In short: the USB-C 5V does **not** go straight onto the board's 5V rail. It
stops at a MOSFET switch, and the DA9091 PMIC (U5) turns that switch on slowly
so the rail's >350µF of capacitance charges without a big inrush spike.

Parts are referred to by board reference (e.g. J1, U5) or part number; find them in the
[Pi 5 Boardview](../boardview/index.md).

## Power Path

Power flows left to right. The PMIC sits off to the side: it *watches* the
input and *drives* the switch, but the power itself goes through the MOSFET.

```mermaid
flowchart LR
    USB(["⚡ USB-C (J1)<br/>5V in"])
    MOSFET["DMG7430LFG<br/>N-ch MOSFET switch<br/>(bottom side)"]
    RAIL(["5V Rail<br/>📍 TP63"])
    LOADS["Rest of board<br/>(USB ports, fan, GPIO 5V …)"]
    BUCKS["DA9091 regulator inputs<br/>pins 7 & 9<br/>→ makes the lower rails"]
    PMIC{{"DA9091 PMIC (U5)<br/>hot-swap controller"}}

    USB == "drain (pins 5–8)" ==> MOSFET
    MOSFET == "source (pins 1–3)" ==> RAIL
    RAIL ==> LOADS
    RAIL ==> BUCKS

    USB -. "① senses input<br/>pin 21 HOTSWAP_DRAIN" .-> PMIC
    PMIC -. "② ramps gate ~400µs<br/>pin 22 HOTSWAP_GATE → ~9.7V" .-> MOSFET
```

Thick arrows carry power; dotted arrows are control/sense signals. The
numbers match the startup sequence below.

!!! note "Why the PMIC appears on both ends"
    The DA9091 shows up twice because it plays two separate roles. Its
    hot-swap controller (pins 21/22) sits on the **input** side and decides
    when to switch the 5V rail on. Once the rail is up, the same chip's
    voltage regulators take their power **from** the rail (pins 7 & 9) to
    make the lower-voltage rails. These are separate functions, so it isn't
    a loop: the hot-swap controller does not need the 5V rail to turn the
    switch on.

## Startup Sequence

| Step | What happens | What you should measure |
|------|--------------|-------------------------|
| **0. Unplugged** | Everything is off. | 0V everywhere. |
| **① Plug in** | 5V from USB-C (J1) reaches the MOSFET drain (pins 5–8) and the PMIC's HOTSWAP_DRAIN sense input (pin 21). The MOSFET is still **off**, so the 5V rail is still empty. | ~5V on MOSFET pins 5–8. TP63 still ~0V. |
| **② Gate ramp** | The PMIC sees the input voltage and ramps HOTSWAP_GATE (pin 22) up over about 400µs. The gate has to go well **above** 5V (~9.7V) to fully turn on an N-channel MOSFET whose source is sitting at 5V. | MOSFET pin 4 (gate) ≈ 9.72V once settled. |
| **③ Rail charges** | As the gate rises, the MOSFET turns on gradually and the 5V rail climbs smoothly instead of jumping, which limits inrush current into the rail's >350µF of capacitance. | TP63 rises to ~5V. |
| **④ Board powers up** | The 5V rail now feeds the rest of the board, and the DA9091's own regulators (pins 7 & 9) start generating the lower rails from it. | TP63 ≈ 5V; downstream rails per [Test Points](../rev-1.1/test-points.md). |

### Reading a failure off the sequence

- **5V at MOSFET drain, but no gate voltage** → stuck at step ①: the PMIC
  isn't driving the gate (PMIC fault, or it's seeing a fault and refusing to
  start).
- **Gate at ~9.7V, but TP63 is low** → stuck at step ③: suspect the MOSFET
  itself, or something shorting the 5V rail.
- **TP63 at 5V, but lower rails missing** → past step ④: the 5V path is
  fine; look at the PMIC's regulators and their outputs.

## MOSFET Pinout — DMG7430LFG-7 (bottom side)

<table style="border-collapse: collapse; text-align: center; font-family: monospace;">
  <tr>
    <td style="border: none; padding: 8px; vertical-align: middle;" rowspan="3">5V Out ➡</td>
    <td style="border: 1px solid #666; padding: 8px; background: #d4edda; color: #1a1a1a;">Pin 1 (Source)</td>
    <td style="padding: 0 20px;" rowspan="4"></td>
    <td style="border: 1px solid #666; padding: 8px; background: #fff3cd; color: #1a1a1a;">Pin 8 (Drain)</td>
    <td style="border: none; padding: 8px; vertical-align: middle;" rowspan="4">⬅ USB-C (5V In)</td>
  </tr>
  <tr>
    <td style="border: 1px solid #666; padding: 8px; background: #d4edda; color: #1a1a1a;">Pin 2 (Source)</td>
    <td style="border: 1px solid #666; padding: 8px; background: #fff3cd; color: #1a1a1a;">Pin 7 (Drain)</td>
  </tr>
  <tr>
    <td style="border: 1px solid #666; padding: 8px; background: #d4edda; color: #1a1a1a;">Pin 3 (Source)</td>
    <td style="border: 1px solid #666; padding: 8px; background: #fff3cd; color: #1a1a1a;">Pin 6 (Drain)</td>
  </tr>
  <tr>
    <td style="border: none; padding: 8px;">⬅ DA9091 Pin 22 (HOTSWAP_GATE) — 9.72V</td>
    <td style="border: 1px solid #666; padding: 8px; background: #cce5ff; color: #1a1a1a;">Pin 4 (Gate)</td>
    <td style="border: 1px solid #666; padding: 8px; background: #fff3cd; color: #1a1a1a;">Pin 5 (Drain)</td>
  </tr>
</table>



## 5V Test Points

See the full [Test Points (Rev 1.1)](../rev-1.1/test-points.md) page for voltage readings.

## Sources

The PMIC pin assignments (HOTSWAP_GATE, HOTSWAP_DRAIN, +5V inputs) were
verified from the [CM5 Reverse Engineering project](https://github.com/schlae/cm5-reveng)
by Tube Time. The Compute Module 5 uses the identical DA9091 PMIC and
DMG7430LFG hot-swap MOSFET circuit.
