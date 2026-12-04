# Development

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Architecture

The integration uses CULFW's MAX!/MORITZ mode over TCP. It is designed for
local operation with existing MAX! hardware, useful diagnostics and room
control performed by the devices themselves.

Its main components are:

- A serial command queue for write operations.
- Acknowledgement-based retries for configuration and control commands.
- A prioritized queue: interactive commands (target temperature, mode) overtake
  background traffic such as time synchronization.
- The CUL's send credit (1 % duty cycle) is read from culfw with `X` instead of
  being estimated; `LOVF` is detected and the packet resent. Firmware with a
  larger budget is picked up automatically.
- State carried in ACKs (mode, valve, target) is applied. Climate entities show
  a new target immediately and report via `command_status`
  (`sending`/`confirmed`/`failed`) whether the device confirmed it; on failure
  they fall back to the confirmed value.
- culfw auto-ACK (`Za<own address>`, like FHEM): telegrams from window
  contacts and wall thermostats addressed to the central are acknowledged at
  once, and wall-thermostat changes are applied immediately.
- Pending configuration delivery for sleeping window contacts, following
  patterns from FHEM and Homegear.
- Persistent storage of known devices and their topology.
- Direct device associations.
- No routine wake-up polling, to limit battery consumption and radio traffic.


## Development

Want to add a language? See [TRANSLATING.md](https://github.com/thnow/MAX-via-Cul/blob/main/TRANSLATING.md) – one JSON file
plus a text block per card, no programming needed.

Run the tests from the repository root (Python 3.14):

```sh
pip install -r requirements_test.txt
python3 -m pytest
uvx ruff check custom_components
```

- `test_protocol.py`: packet encoding and decoding
- `test_coordinator_queue.py`: the coordinator against a simulated CUL
  (`fake_cul.py`): ACKs, retries, lost packets, LOVF, send budget,
  priorities, superseded commands and reconnects
- `test_coordinator_week_profile.py`: week profile uploads with lost
  packets, an unreachable thermostat, single-day changes, a newer profile
  replacing a pending one and a restart with an unfinished upload
- `test_coordinator_wall_thermostat.py`: room sensors, one virtual wall
  thermostat per room, relinking (remove first), rejected links and the
  separation of shared setups from 0.6.2
- `test_valve_config.py`: ConfigValve telegram, factory settings for values
  never set, values kept between changes, stored only after the ACK
- `test_virtual_contact_source.py`: virtual window contacts following a
  sensor, quick open/close, unavailable sensors, catching up missed changes,
  few background re-sends to a silent thermostat and real changes overtaking
  them

Repository layout:

- `hacs.json` in the repository root
- `custom_components/cul_max/manifest.json` with `config_flow: true`
- integration code below `custom_components/cul_max`
- no generated Python caches committed


## License and Acknowledgements

See [LICENSE](https://github.com/thnow/MAX-via-Cul/blob/main/custom_components/cul_max/LICENSE) for the project's GNU General Public License, version 3.

This integration builds on the extensive protocol knowledge and practical
experience of FHEM and Homegear. Special thanks to the FHEM `10_MAX.pm` and
`14_CUL_MAX.pm` modules for message construction, schedules, time handling
and association logic, and to Homegear for its peer, queue and pending
configuration model.

The reference files include these author and copyright notices:

- FHEM `10_MAX.pm` and `14_CUL_MAX.pm`: Matthias Gehre and Wzut; GNU General
  Public License, version 2 or later.
- Homegear `MAXCentral.cpp` and `MAXPeer.cpp`: Copyright 2013–2019 Homegear
  GmbH; GNU General Public License, version 3 or later, with a documented
  OpenSSL linking exception.
