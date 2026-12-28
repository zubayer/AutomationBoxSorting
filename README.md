# AutomationBoxSorting

An interactive, nine-step lesson on how a PLC (programmable logic controller) and ladder logic work, built around a conveyor that sorts tall boxes from short ones.

Press START and STOP, send boxes, and watch four live rungs respond. You can also slow the program down and step through one scan at a time.

## Pages

- `index.html`: the interactive lesson. The **See the picture story** button at the top opens the second page.
- `story.html`: one working period in eleven pictures (start, random box heights, empty belt, stop), what every rung part does and why, and a live belt with random boxes.

## Run it

Open `index.html` in any browser, with `story.html` in the same folder. There is no build step. The font loads from Google Fonts, with a system font as fallback.

## What the program does

| Network | Rung | Job |
| --- | --- | --- |
| 1 | `M1 = (START OR M1) AND NOT STOP` | Runs the conveyor |
| 2 | `Y1 = (S1 OR Y1) AND NOT T1.Q` | A tall box breaks beam S1 and the gate drops |
| 3 | `T1 = TON(IN: Y1, PT: 2.4 s)` | Times how long the gate stays down |
| 4 | `C1 = CTU(CU: Y1, PV: 20)` | Counts tall boxes |

Step 9 adds `AND NOT C1.Q` to Network 1, so the belt stops at 20 tall boxes.

## Faults left in on purpose

- **Step 8:** stopping the belt with a box on the gate does not stop the timer, so the box goes to the wrong lane.
- **Step 9:** a box parked in the beam is counted again every 2.4 s.

## Limits

This is a teaching simulation, not code for a real machine. Emergency stops belong in a separate safety circuit.

## Credit

The diverter example was inspired by the "Diverter I/O Tour" reel by gtec.eletrica. The drawing, simulator and lesson were made for this project.
