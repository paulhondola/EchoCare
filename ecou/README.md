# Ecou

The home node built as a small robot on an Arduino UNO Q, for the hackathon. The design, parts and wiring are in [docs/specs/echocare/08-ecou.md](../docs/specs/echocare/08-ecou.md) (P23–P26, proposed; Puiul, P27, was dropped).

| Path | What |
|---|---|
| `app/` | The App Lab app: `sketch/` runs on the UNO Q's STM32, `python/` on its Linux side. `ECOU_RUN` picks the robot (default), the bring-up test or gesture recording |
| `app/python/sensing.py` | The signal processing, testable on a laptop: echo to metres, the room baseline, the Kalman tracker, the gesture rules, the floor search, the cooling forecast |
| `app/python/robot.py` | The mode machine: Look, Search, Ask, Quiet (08 §2.1) |
| `app/python/node_ble.py` | The phone's GATT service (04 §3) |
| `tests/` | `sensing.py`'s tests |
| `spikes/s14_ble_node.py` | Spike S14: the UNO Q's Linux side as the home node's BLE GATT server |
| `docs/wiring.html` | The wiring diagram: pin map, one schematic per part, the multimeter checks. Open it in a browser |
| `docs/assembly.html` | How the robot goes together: front, side and top views, and the build steps for the pan and tilt build |
| `cad/EcouC/` | A Fusion script for the low build of 08 §1.1 with an arm: the case, the head, the arm and the button's knob, as STEP and STL |

## Bring-up test

1. Wire the parts as in [docs/wiring.html](docs/wiring.html) (08 §1 in words). One servo can take the board's 5V. With two or three, power them from their own 5 V supply and join its GND to the board's GND.
2. The pins are set at the top of `app/sketch/sketch.ino`. The tilt servo is on D10; `PIN_ARM` stays `-1` until the arm is fitted, and `PIN_TILT` goes back to `-1` for the one-servo build.
3. In App Lab, create an app and copy `app.yaml`, `sketch/` and `python/` into it. The sketch needs the Servo library 1.3.0 or later, the first release with Zephyr support. `sketch.yaml` asks for it.
4. Run it. The console prints each step, what you should see on the robot, and the measurements:
   - **Matrix**: every face for a second.
   - **Display**: `8888`, `1234`, `-5°C`, `21°C`.
   - **Temperature**: good and failed readings over 6 seconds.
   - **Neck and arm**: five head positions, the arm through 0°, 90° and the flag, then shiver and fan.
   - **Eyes, streaming**: pings a second, distances with and without a hand at 20 cm.
   - **Eyes, sweep**: 37 steps from 0° to 180°, drawn as bars.
   - **Ask**: „BINE?” scrolling, with a countdown on the display.

Paste the console output into the conversation or an issue when something says `CHECK` or `ERROR`.

## Spike S14

Runs on the UNO Q's Debian directly, not inside App Lab, since App Lab runs apps in a container that may not reach BlueZ.

```bash
# on the board: adb shell, or ssh
systemctl status bluetooth          # BlueZ running?
bluetoothctl show                   # the adapter, powered and with "LE" in its roles?
python3 -m venv ~/s14 && ~/s14/bin/pip install bless
~/s14/bin/python s14_ble_node.py --name Ecou-TEST
```

On an Android phone, in nRF Connect:

1. Scan, find `Ecou-TEST`, connect. Then try **Bond** too: P20 expects a bonded phone.
2. Raise the MTU to 185 (the menu ⋮ → Request MTU).
3. Turn on notifications for every characteristic of the `ec0f0000-…` service. A room reading arrives every 5 seconds.
4. Type `s` and Enter on the board: an SOS press repeats every 3 seconds. Write its `id` to Acknowledge (`ec0f0004-…`, as text) and it stops.
5. Same with `f`: the fall carries a 37-point scan, so it only arrives whole with the larger MTU.
6. Write `red` to Light and `cold_soon` to Room state; the board logs both.
7. `q` prints a summary.

Record in [spike-results.md](../docs/specs/echocare/spike-results.md):

- whether advertising, connecting, bonding, notifications and writes worked;
- the MTU you got;
- whether the link survived 10 minutes with the phone screen off;
- and, with the App Lab app running at the same time, whether the Bridge still works.

If the Linux side cannot advertise or serve, the fallback is in 08 §6: the spare R4 WiFi becomes the BLE node with `ArduinoBLE`.

## Running the robot

`ECOU_RUN` in the app's environment, or `DEFAULT_RUN` in `app/python/main.py`:

| Value | What runs |
|---|---|
| `robot` | Ecou itself. It first calibrates for a few seconds: keep the room in front of it empty |
| `test` | The bring-up test above |
| `record` | Gesture samples for the model (S15): `data/gestures.csv`, one row per 2-second sample |

`ECOU_DEMO=0` switches to the real timers (06 §3); the default is demo mode. `HAS_TILT = False` at the top of `robot.py` is the one-servo build, the default: Ecou sits 20–30 cm above the floor and sweeps it level (08 §1.1). With a tilt servo, set `HAS_TILT = True`, `PIN_TILT = 10` in the sketch, and `TILT_FLOOR` once Ecou sits on its shelf: the tilt at which the beam meets the floor 1.5–2.5 m away.

`requirements.txt` asks for `bless`, the BLE server. Every characteristic needs an encrypted, paired link, so only the senior's paired phone reads the room or writes the light (P20). If BlueZ cannot pair from App Lab (S14), `ECOU_PAIRING=0` drops that for the demo table only: any phone in range could then read and write the node. If App Lab cannot reach Bluetooth from its container (S14), Ecou runs without a phone and shows the asleep face.

## The first evening with the parts

In this order; each step needs only the ones before it. Note every result in [spike-results.md](../docs/specs/echocare/spike-results.md) with the date.

1. **Wire on the desk, no case.** One servo on D9, the HC-SR04, the DHT11 and the display, as in [docs/wiring.html](docs/wiring.html). Do the multimeter checks before power-on, above all the Echo divider: the UNO Q's pins are 3.3 V.
2. **S14, before anything else** (above). If bonding fails, try `ECOU_PAIRING=0`. If the Linux side cannot serve at all, the spare R4 WiFi becomes the BLE node (08 §6). Everything else waits on this.
3. **Bring-up test** (`ECOU_RUN=test`). Watch for S17: if the board resets when the servo moves, give the servo its own 5 V supply.
4. **The phone.** On the senior's Android phone, sign in as the demo senior, open „Senzor din casă”, save the node, and allow the battery exemption. Within a minute the dashboard's seniors list shows „Cameră …°C”.
5. **S19.** An ice pack on the DHT11 for 10 minutes. Ecou should shiver (`cold_soon`) before the display reaches 16, and the call should ring after the demo hold time.
6. **S16 on a box.** Tape the sensor and servo to a box so the beam is 20–30 cm above the table. A rolled-up duvet at 1.5, 2 and 2.5 m, 20 tries each, then 20 empty sweeps.
7. **W4.** Leave the phone with its screen off for an hour; readings must keep reaching FastAPI.

## Demo checklist (W8)

Before each run of 08 §7:

- [ ] The backend is in demo mode (`DEMO_MODE`, on by default) and `ECOU_DEMO=1` on Ecou.
- [ ] As a backup if Ecou fails on stage: `cd backend && uv run python scripts/seed.py --reset` gives Gheorghe a room at 14°C and an open floor fall with its map.
- [ ] The senior's phone is paired with Ecou, signed in as the demo senior, charged, screen on.
- [ ] The watch is on the wrist with the EchoCare app open and the phone connected.
- [ ] The DAS phone is signed in as DAS on duty; the dashboard is on the big screen.
- [ ] An ice pack and a rolled-up jacket are on the table; the room in front of Ecou is empty while it calibrates.

Run the 60 seconds three times in a row and note what failed. Done when three runs pass with no restart.

## Printing the low build

`cad/EcouC/EcouC.py` builds variant C: 2 SG90s (pan and arm), one HC-SR04 in the head, the 0.96" OLED and the MAX9814 in the front wall, the DHT11 in the back wall, a 6×6 tactile button under a printed knob, and the UNO Q lying flat under a window for its matrix.

1. In Fusion: Utilities → Add-Ins → Scripts and Add-Ins → **+** next to My Scripts → pick `cad/EcouC` → Run.
2. It opens a new design with one component per part, in assembled position, and writes `ecou_c.step` and `stl/<part>.stl` next to the script.
3. Measure your parts first and change the values at the top of the script, then run it again: `HC_PITCH`, `OLED_HOLE_DX` and `OLED_HOLE_DZ`, `BTN_H`. Print `TestPlate` before anything else.

| Part | On the bed | Supports |
|---|---|---|
| Tray | floor down | no |
| Lid | top face down | no |
| Head | its front face down | no |
| HeadBack, ButtonPlate, Arm, TestPlate | flat | no |
| Knob | cap down | no |

PLA, 0.2 mm layers, 3 walls, 20 % infill. Screws: M3 for the lid and the head's back, self-tapping into PLA; the SG90s' own screws for their ears and horns; M2 for the OLED. Fit the arm servo with its shaft towards the back. Each part is under 175 mm, so any printer takes it.

## Tests

From the repository root, with uv: `uv run --no-project --with pytest python -m pytest ecou/tests`.
