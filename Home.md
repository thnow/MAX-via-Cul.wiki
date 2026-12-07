# MAX! via CUL

*English · [Deutsch](DE-Startseite)*

Home Assistant custom integration for eQ-3 MAX! devices connected through a
CUL or CUNO running CULFW.

This integration is for people who still have working MAX! heating hardware.
eQ-3 has discontinued the MAX! system: the MAX! Cube with its software and app
still works, but gets no updates any more. This integration takes over the
Cube's job in Home Assistant: it talks directly to a CUL/CUNO (or a MAX! Cube
flashed with a-culfw) over TCP or USB and implements the MAX!/MORITZ protocol
itself, fully local.

> [!IMPORTANT]
> **You need a CUL/CUNO radio or a MAX! Cube flashed with [a-culfw](https://github.com/heliflieger/a-culfw).**
> A MAX! Cube with its original eQ-3 firmware does **not** work with this
> integration – it talks the MAX! radio protocol itself, through CULFW.
> Flashing replaces the Cube's firmware; the eQ-3 software and app no longer
> work with it afterwards.

[![Open your Home Assistant instance and add this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thnow&repository=MAX-via-Cul&category=integration)

## What You Get

- UI setup through Home Assistant config flow
- Pairing for MAX! heating thermostats, wall thermostats and shutter contacts
- `climate` entities for heating and wall thermostats
- Week profile editing with draft, save and discard workflow
- Comfort, eco, window-open and measurement-offset configuration entities
- Boost duration and boost valve position per radiator thermostat, plus
  decalcification time and valve limits
- Real MAX! group IDs and link partners written to the devices
- Virtual MAX! shutter contacts for external sensors such as Zigbee, Matter or IKEA
- Services for room association, topology export/import and repair workflows
- Diagnostics for last seen, last ACK, retries, stale state, pending config and profile validation
- Lovelace week profile card: coloured timeline per day, status, inline editing,
  one card for several thermostats of a room
- Optional external room sensor per radiator thermostat (virtual wall
  thermostat), e.g. a thermometer on the desk instead of the sensor behind the
  curtain
- Vacation mode: whole flat (or selected rooms) to e.g. 16 °C until your
  return; the thermostats switch back to their program on their own, with
  optional preheating and restore of manual settings
- Fast, confirmed commands: the CUL's real send budget, prioritized queue and
  device acknowledgements; detection of devices still paired with an old Cube
- Dashboard cards for pairing (name, area and room links in one step), the
  vacation and the transmission queue
- Presets `eco`/`comfort` for schedulers, `−`/`+` until the next switching point

## Documentation

| Page | What it covers |
|---|---|
| [Installation and setup](Installation-and-Setup) | Hardware, HACS or manual install, quick start, connection settings |
| [Pairing and reset](Pairing-and-Reset) | Pairing thermostats, wall thermostats and contacts, factory reset, devices still paired with an old Cube |
| [Common workflows](Common-Workflows) | Rooms, Zigbee/Matter contacts, room thermometer, boost, schedulers, away and summer mode, Eco push button |
| [Dashboard cards](Dashboard-Cards) | Week program, vacation/summer, transmission queue, pairing and topology cards |
| [Vacation mode](Vacation-Mode) | Lowering the whole flat until your return, preheating |
| [External room sensor](Room-Sensor) | A thermometer in the room instead of the sensor at the radiator |
| [Window contacts](Window-Contacts) | MAX! contacts and virtual contacts fed by other sensors |
| [Entities and diagnostics](Entities-and-Diagnostics) | What each device provides, diagnostic sensors, schedule validation |
| [Topology, backup and migration](Topology) | Topology picture, export/import, cleaning up after a migration |
| [Services and examples](Services-and-Examples) | All services with examples |
| [Radio budget and reliability](Radio-Budget-and-Reliability) | The 1 % rule, send order, retries |
| [Troubleshooting](Troubleshooting) | Common problems and known limitations |
| [Development](Development) | Architecture, tests, translations, license |

Related project: [eq3_max](https://github.com/ma-schmitz/eq3_max) by ma-schmitz, another Home Assistant integration for MAX! via CUL.

Questions and ideas: [Discussions](https://github.com/thnow/MAX-via-Cul/discussions) · Bugs: [Issues](https://github.com/thnow/MAX-via-Cul/issues) · Changes: [Changelog](https://github.com/thnow/MAX-via-Cul/blob/main/README.md#changelog)
