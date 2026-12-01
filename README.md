# petlibro-plaf101-jailbreak

[![Status](https://github.com/majabojarska/petlibro-plaf101-jailbreak/actions/workflows/status.yaml/badge.svg)](https://github.com/majabojarska/petlibro-plaf101-jailbreak/actions/workflows/status.yaml)

Guide and sources for jailbreaking the Petlibro PLAF101 pet feeder from the Tuya cloud.

> [!NOTE]
> This is a work in progress.

![](./img/readme.webp)

## Setup development environment

```sh
# Optional: create and activate virtualenv

pip install -r requirements.txt
cp secrets.yaml.example secrets.yaml
```

Install [Lefthook](https://github.com/evilmartians/lefthook) and ensure
`gitleaks` is available on `PATH`, then enable the hooks:

```sh
lefthook install
```

The pre-commit hook scans staged changes for secrets and validates the
ESPHome configuration. Never commit `secrets.yaml`.

## ESP32-C3 Super Mini wiring

The firmware targets the generic ESP32-C3 Super Mini. GPIO numbers below are
chip GPIO numbers; the corresponding board labels are included for clarity:

| Function | Board pin | GPIO |
| --- | --- | --- |
| Motor driver | IO5 | GPIO5 |
| FEED button | IO1 | GPIO1 |
| REC button | IO0 | GPIO0 |
| SET button | IO3 | GPIO3 |
| Motor endstop | IO10 | GPIO10 |
| Blue LED | IO6 | GPIO6 |
| Red LED | IO7 | GPIO7 |

GPIO2, GPIO8, and GPIO9 are intentionally unused because they are strapping
pins or control boot/download mode. GPIO20 and GPIO21 are used for I²C SDA and SCL. Hardware UART logging is
disabled; ESPHome logs remain available through the native API. GPIO6 and
GPIO7 need normal boot-time levels; avoid strong external pulls or heavy loads
on those pins. GPIO5 is retained
for the motor driver connection and must not be pulled to an unexpected level
during reset or flashing.

The physical buttons use internal pull-ups and are active-low. An I²C display
can use GPIO20 (SDA) and GPIO21 (SCL); use 3.3 V pull-ups, typically 4.7 kΩ.

## Feeding controls

The **Scoop count** select chooses `0` through `6` scoops. The **Feed
configured scoops** button snapshots that selection and starts a feed; changing
the selection alone never starts the motor. The physical FEED button uses the
same configured value.

Setting the scoop count to `0` ignores the request and never starts the motor.
The read-only **Motor Running** diagnostic reports the actual motor output.
Feed faults, results, requested scoops, dispensed scoops, and Wi-Fi signal
strength are also exposed diagnostically. If the motor is activated
independently, the next endstop click stops it as a safety measure.

If no endstop click is detected within the configured
`motor_runaway_timeout_ms` (currently 3000 ms), the motor is stopped and the
feed is reported as a runaway fault.

## Known issues

Some ESP32-C3 access-point combinations can repeatedly fail authentication
with `AUTH_EXPIRE`, even when the credentials are correct. This is tracked in
[arduino-esp32#6767](https://github.com/espressif/arduino-esp32/issues/6767).
The configuration therefore retains `wifi.output_power: 8.5dB` as a workaround.
If Wi-Fi is stable with your access point, higher output power can be tested,
but revert to `8.5dB` if `AUTH_EXPIRE` returns.

## Local feeding schedule

Four daily schedules are compiled into the firmware and run locally using
SNTP; Home Assistant is not required at feeding time. Configure the
`schedule_*_hour`, `schedule_*_minute`, and `schedule_*_scoops` substitutions
in `petlibro-plaf101.yaml`.

Set a schedule's scoop count to `0` to disable that scheduled feeding without
removing its time slot.

The scheduler requires valid network time, suppresses duplicate execution
within a calendar day, and skips a slot if another feeding is already active.
It does not replay missed feedings after reboot or time synchronization.
