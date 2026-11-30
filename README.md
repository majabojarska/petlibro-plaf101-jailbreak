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

## To-do

- LEDs for communicating error states.
- Export error states via binary sensors.
- Overrun protection.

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
| Status LED | IO2 | GPIO2 |

GPIO8 and GPIO9 are intentionally unused because they control boot/download
mode. GPIO20 (RX) and GPIO21 (TX) remain available for the hardware UART and
ESPHome logger output. GPIO2, GPIO6, and GPIO7 need normal boot-time levels;
avoid strong external pulls or heavy loads on those pins. GPIO5 is retained
for the motor driver connection and must not be pulled to an unexpected level
during reset or flashing.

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
