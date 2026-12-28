<p><img src="docs/cover.png" width="100%" alt="Traffic Light Controller. 3 chips, 2 flip-flops, 2 AND gates. The signals between the chips are drawn as roads that lead to a traffic light."></p>

# Traffic Light Controller

A traffic light that runs by itself on a breadboard: red, green, yellow, then red again. There is no microcontroller and no code, only three logic chips.

<p><img src="docs/demo.webp" width="100%" alt="The real breadboard running one full cycle, with the matching state highlighted below it"></p>

The video is the real board. The circles under it show the state that the two flip-flops hold at that moment.

**Full report:** [report.pdf](docs/report.pdf), 15 pages with the truth tables, K-maps, circuit, pin connections, timing and tests.

## How it works

| Block | Chip | Job |
| --- | --- | --- |
| Clock | NE555 | Gives one pulse every 1.25 s |
| Counter | 74LS74 | Two D flip-flops remember the state, B and A |
| Decoder | 74HC08 | Two AND gates read the state and choose the light |
| Lights | 3 LEDs | Only one is on at a time |

```mermaid
stateDiagram-v2
    direction LR
    s00: 0 0 - Red
    s01: 0 1 - Red
    s11: 1 1 - Green
    s10: 1 0 - Yellow
    s00 --> s01: clock
    s01 --> s11: clock
    s11 --> s10: clock
    s10 --> s00: clock
```

Red gets two of the four states, so it stays on twice as long as green or yellow.

## From the state table to two gates

| B A now | B A next | Red | Yellow | Green |
| --- | --- | --- | --- | --- |
| 0 0 | 0 1 | 1 | 0 | 0 |
| 0 1 | 1 1 | 1 | 0 | 0 |
| 1 1 | 1 0 | 0 | 0 | 1 |
| 1 0 | 0 0 | 0 | 1 | 0 |

<p><img src="docs/k-maps.png" width="100%" alt="Five K-maps. D of A = B', D of B = A, Red = B', Yellow = B AND A', Green = B AND A"></p>

After the K-maps, three of the five signals are only wires. The other two, yellow and green, need one AND gate each.

**Why the order is 00, 01, 11, 10.** This is Gray code: only one bit changes at each step. With the normal order (00, 01, 10, 11), the counter needs an XOR gate, which means one more chip.

## Circuit

<p><img src="docs/circuit.png" width="100%" alt="Circuit diagram with the pin numbers of the NE555, 74LS74 and 74HC08"></p>

<table>
<tr>
<td width="50%"><img src="docs/board-drawing.png" width="100%" alt="Drawing of the breadboard with every wire"><br>Every wire on the breadboard</td>
<td width="50%"><img src="docs/board.jpg" width="100%" alt="Photo of the real breadboard"><br>The real board</td>
</tr>
</table>

<details>
<summary><b>Parts list</b></summary>

| Part | Quantity |
| --- | --- |
| NE555 timer | 1 |
| 74LS74 dual D flip-flop | 1 |
| 74HC08 quad AND gate | 1 |
| LEDs: red, yellow, green | 3 |
| Resistors: 330 Ω | 3 |
| Resistors: 10 kΩ, 100 kΩ | 1 each |
| Capacitors: 10 µF, 100 nF | 1 each |
| Breadboard, 23 circuit wires, 5 V supply | |

</details>

## Calculated and real time

T = 0.693 × (RA + 2RB) × C1 = 0.693 × (10 kΩ + 200 kΩ) × 10 µF = **1.46 s**

| | Clock period | Red | Green | Yellow | Full cycle |
| --- | --- | --- | --- | --- | --- |
| Calculated | 1.46 s | 2.9 s | 1.5 s | 1.5 s | 5.8 s |
| Measured from the video | 1.25 s | 2.5 s | 1.25 s | 1.25 s | 5.0 s |

The real times are 14% shorter. The likely reason is C1: an electrolytic capacitor can be about 20% away from the value printed on it.

## Changing the times

| Change | Result |
| --- | --- |
| RA: 100 kΩ in place of 10 kΩ | Everything about 1.4 times slower |
| C1: 100 µF in place of 10 µF | Everything about 10 times slower |
| One more 10 kΩ, from NE555 pin 5 to A | Only yellow gets clearly shorter: 1.0 s in place of 1.5 s |

The last one is closer to a real road, where yellow is only the short change between green and red. It works because pin 5 sets the voltage where C1 stops charging. In yellow, A is 0 and pulls this voltage down, so the pulse ends sooner. I tested it in a simulation, not on the board yet. The numbers are on page 13 of the report.

## How I tested it

I built the board one chip at a time and tested it after each one, so a mistake could only be in the last part I added.

1. **Clock:** the red LED blinks without stopping.
2. **Counter:** red stays on for two pulses, then off for two.
3. **Decoder:** red, green and yellow, one at a time.

## Known limits and next steps

- The 74LS74 drives the 74HC08 directly. It works on my board, but the high output of an LS chip is [not guaranteed to be high enough for an HC input](https://www.ti.com/lit/pdf/scla011). A 74LS08 or 74HCT08 has the same pins and fixes this.
- The inputs of the two free AND gates should be tied to GND.
- Next: a second road. The two free gates and three more LEDs are enough, with no new chip.

## Author

**Mohamed El Tarabishy**, Computer Science student at the Arab Academy for Science, Technology and Maritime Transport (AASTMT), College of Computing and Information Technology.

Bonus project for the Digital Logic Design course, Dr. Radwa Khalil, December 2026. It earned the full bonus, 5 out of 5. I learned the basics with the [Digital Logic videos by Ayatallah Salem](https://www.youtube.com/@ayatallahahmed1659).

**AI use:** an AI assistant (Claude) helped with the design, a step-by-step build guide, the report and this page. I wired and tested the board myself.
