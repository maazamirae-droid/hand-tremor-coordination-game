# Hand Tremor and Coordination Game

An Arduino-based hand-steadiness game that challenges the user to hold a joystick on an off-centre target for 10 seconds. The system samples the joystick position in real time, measures average distance from the target (drift) and average movement between samples (shake), and converts the result into a 0–100 score displayed on an LCD.

> **Disclaimer:** This is an educational demonstration of hand steadiness and coordination. It is **not** a medical device, a tremor test, or a diagnostic tool, and it has not been clinically validated.

## Features

- **Off-Centre Target Challenge:** The player must hold the joystick at X = 768, Y = 512 — halfway to one side — rather than letting it rest at its natural centre, so the hand has to actively maintain position.
- **Real-Time Sampling:** Joystick X/Y positions are read every ~20 ms throughout the 10-second trial.
- **Drift Measurement (D):** Calculates the average Euclidean distance from the target across all samples.
- **Shake Measurement (S):** Calculates the average movement between consecutive samples, capturing small rapid movements separately from overall drift.
- **Instant Score:** Converts drift into a 0–100 score (`score = 100 − drift/3`, clamped to 0–100) shown on the LCD with the D and S values.
- **Best-Score Tracking:** Keeps the best score of the session on the start screen.
- **Audio Cues:** An active buzzer beeps at the start and end of each trial.
- **Guided Setup:** A 3-second aiming phase shows live X/Y readings so the player can find the target before timing begins.

---

## Hardware Components

- Arduino UNO R3 + USB cable
- Joystick module (with push-button switch)
- LCD1602 module + 10kΩ potentiometer
- Active buzzer
- 220Ω resistor
- Breadboard & jumper wires (male-to-male and female-to-male)

---

## Circuit Connections

Keep the USB cable unplugged while wiring. Connect Arduino **5V** to the breadboard's red rail and **GND** to the blue rail.

### LCD1602 Pinouts

- **LCD VSS** -> GND
- **LCD VDD** -> 5V
- **LCD V0** -> Potentiometer middle pin (outer pins to 5V and GND)
- **LCD RS** -> Arduino D12
- **LCD RW** -> GND
- **LCD E** -> Arduino D11
- **LCD D4** -> Arduino D5
- **LCD D5** -> Arduino D4
- **LCD D6** -> Arduino D3
- **LCD D7** -> Arduino D2
- **LCD A (Backlight +)** -> 5V via 220Ω resistor
- **LCD K (Backlight -)** -> GND
- LCD pins D0–D3 are left unconnected.

### Joystick Module

- **GND** -> GND
- **+5V** -> 5V
- **VRx** -> Arduino A0
- **VRy** -> Arduino A1
- **SW** -> Arduino D7

### Active Buzzer

- **Positive (+, longer leg)** -> Arduino D8
- **Negative (-)** -> GND

---

## How It Works

1. **Start:** The LCD shows "Press stick" and the session's best score. Pressing the joystick button starts a trial.
2. **Aim (3 seconds):** Live X/Y readings are displayed so the player can move to the target position (X768, Y512).
3. **Hold (10 seconds):** After a beep, the Arduino samples the joystick position roughly every 20 ms while counting down on the LCD.
4. **Drift (D):** For each sample, the Euclidean distance from the target is calculated; D is the average of these distances over the trial.
5. **Shake (S):** For each sample, the distance moved since the previous sample is calculated; S is the average of these movements, reflecting small rapid motion.
6. **Score:** `score = constrain(100 - drift / 3, 0, 100)`. A second beep marks the end, and the LCD shows the score with D and S for 5 seconds.

---

## Setup & Upload

1. Wire the circuit as above with USB unplugged.
2. Plug in the USB cable and open the Arduino IDE.
3. Select **Tools > Board > Arduino Uno** and your board's port under **Tools > Port**.
4. Open `tremor_game/tremor_game.ino`.
5. Click **Upload**.
6. If the LCD is blank or shows only blocks, turn the potentiometer slowly to adjust contrast.

## How to Play / Test Protocol

1. Press the joystick button. Use the 3-second aiming phase to reach X ≈ 768, Y ≈ 512. If X drops towards 256, push the stick the opposite way.
2. After the beep, hold as steady as possible for 10 seconds.
3. Record the Score, D and S values shown at the end.
4. For a fair comparison, do 5 trials with each hand, resting your arm the same way each time, then change one variable at a time (for example, arm rested vs. unsupported).

Full trial data is included in [`docs/results.csv`](docs/results.csv).

## Results

10 trials, alternating hands, arm rested in the same position throughout:

| Hand | Mean score | Mean D (drift) | Mean S (shake) |
|---|---|---|---|
| Dominant | 92 | 24 | 2.0 |
| Non-dominant | 87 | 39 | 3.0 |

The dominant hand outscored the non-dominant hand in every trial. The non-dominant hand drifted 62.5% further from the target on average and showed 50% more shake, so it was both less accurate and less smooth. See the [full report](docs/REPORT.md) for the complete data and analysis.

## Troubleshooting

| Problem | Check |
|---|---|
| No backlight | LCD A, K and the 220Ω resistor |
| Text missing or garbled | RS, E and D4–D7 wires; potentiometer contrast |
| Pressing the stick does nothing | SW is on D7 |
| X and Y don't change | VRx on A0, VRy on A1, joystick power |
| Buzzer silent or faint | Leg direction, and that it is the active buzzer |
| Upload fails | Board and port selection |

## Known Limitations

- The joystick measures only small thumb/hand movements at the stick, not whole-hand or arm tremor.
- The score formula is an arbitrary design choice, not a clinically meaningful scale.
- Sampling is nominally every 20 ms, but LCD updates add overhead, so the true sample rate is slightly lower and not perfectly uniform.
- Results depend on grip, arm support, joystick spring stiffness and practice, so scores are only comparable under identical conditions.
- The system has not been clinically validated and must not be used for diagnosis.

## Full Report

See [`docs/REPORT.md`](docs/REPORT.md) for the full project report.

## License

This project is licensed under the MIT License.
