# Dashboard cards

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Dashboard Cards

The integration registers its cards automatically (Lovelace storage mode);
they appear in the card picker. After an update reload the browser
(Ctrl+F5 / pull down in the app) if a card still looks old.

| Card | Purpose | Options |
| --- | --- | --- |
| `custom:cul-max-week-profile-card` | Week program per room: coloured timeline, status, editing, `−`/`+`, copy from another room, room sensor | `entity` or `entities`, `title`, `show_current_temp`, `editable`, `quick_change` |
| `custom:cul-max-vacation-card` | Vacation for the whole flat: return date/time, temperature, preheating | `title` |
| `custom:cul-max-pairing-card` | Pairing with countdown, name suggestion, area and room links | `title` |
| `custom:cul-max-queue-card` | What waits for radio time, send budget, estimated time; remove queued commands | `title` |
| `custom:cul-max-topology-card` | Topology picture; a click opens it in full size in a new tab | `entity` (default: all CULs), `title` |

### Recommended dashboard

Paste this as a new view (*Edit dashboard > ⋮ > Raw configuration editor*) and
replace the entity IDs with yours:

```yaml
title: Heizung
cards:
  - type: custom:cul-max-vacation-card
  - type: custom:cul-max-week-profile-card
    entity: climate.thermostat_living_room
  - type: custom:cul-max-week-profile-card
    title: Kitchen
    entities:            # several thermostats of one room in one card
      - climate.thermostat_kitchen_left
      - climate.thermostat_kitchen_right
  - type: custom:cul-max-queue-card
  - type: custom:cul-max-topology-card
  - type: custom:cul-max-pairing-card
```

The week program card shows each day as a coloured 24 h timeline with a "now"
marker, the next switching point and status notices (window open, deviation
from the schedule, upload progress), and lets you edit a day directly in the
card, including copying it to other days or from another room.


## Weekly schedule Lovelace card

MAX! devices cannot report their week program. If a program was set outside
Home Assistant (e.g. with the old Cube) the card shows those days as
"unbekannt" (unknown). Tapping a day still opens the editor (starting from the
eco/comfort temperatures); "Auch übernehmen für" sets several days at once.

**A bit warmer or cooler:** while all thermostats of the card run their week
program (auto), the card shows `−`/`+` (0.5 °C steps) below the chips. The
change lasts until the next switching point ("19,5 °C bis 22:00, danach 18 °C
laut Plan"); then the thermostat follows its program again by itself. Several
taps are collected into one command per thermostat; with several thermostats
in the card (e.g. a kitchen without wall thermostat) all of them change.
"Zurück zum Plan" undoes it right away. Disable with `quick_change: false`.

**Program from another room:** in the day editor, "Aus anderem Raum übernehmen
…" lists the other MAX! thermostats with a known program (by area). "this day
only" fills the editor so it can still be adjusted; "whole week" shows a
preview and then uploads all known days (identical days are skipped).

**Room vacation:** the airplane at the top lowers only this room until a date,
see [Room vacation](Vacation-Mode#room-vacation).

**Several thermostats in one card:** "⋮" opens a chooser; tapping a
thermostat's status row opens exactly that one.

In Lovelace storage mode, the integration registers its card resource
automatically and makes it available in the visual card editor.

```yaml
type: custom:cul-max-week-profile-card
entity: climate.bathroom_thermostat
title: Bathroom weekly schedule
```

Existing manual `/local/cul-max-week-profile-card.js` resource entries are
migrated to the embedded path in storage mode. In YAML mode, register
`/cul-max/cul-max-week-profile-card.js` manually as a `module` resource.
Reload the browser after initial registration or an update if necessary.

Options: `entity` or `entities`, `title`, `show_current_temp` (default `true`),
`editable` (default `true`), `quick_change` (default `true`) and
`room_vacation` (default `true`).

Several radiator thermostats in a room without a wall thermostat can share one
card:

```yaml
type: custom:cul-max-week-profile-card
title: Kitchen weekly schedule
entities:
  - climate.kitchen_left
  - climate.kitchen_right
```

![Shared card for two thermostats](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/shared-room-card.png)

Each thermostat gets a status line (the shared part of the names is dropped,
e.g. "left"/"right"). Days with identical profiles show one timeline; days that
differ are marked "≠" and show one timeline per thermostat. An edited day is
uploaded to all thermostats of the card, one after the other. The visual editor
offers "Weitere Thermostate im selben Raum" for this.

![Week profile card](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/week-profile-card.png)

The card shows:

- A 24 h timeline per day, coloured by temperature (off grey, cool blue, eco
  teal, comfort orange to red), with switching times below.
- Today highlighted, a "now" marker and the active segment outlined.
- Mode, target, current temperature and valve position, plus the next
  switching point (e.g. `morgen 06:05 → 22 °C`).
- A notice when the weekly program is not active (manual, off, boost or
  vacation).
- Notices when a window is open, the thermostat deviates from the schedule, a
  schedule upload is still in progress (open packets and last error) or a
  command was not confirmed.

Editing:

![Editing a day](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/week-profile-editor.png)

- Tap a day to open the editor: change switching times (`hh:mm`, 5-minute
  steps) and temperatures (4.5–30.5 °C, 4.5 = off), add or remove points (at
  most 13 per day).
- Copy the day to other days (shortcuts Mon–Fri, Sat–Sun, all).
- "Übertragen" validates the input and sends only the affected days through
  `cul_max.set_week_profile_days`; errors are shown in the editor.
- Schedules inherited from a linked wall thermostat are read-only here; edit
  them on the wall thermostat.

The three-dot button opens the climate entity's more-info dialog (with several
thermostats a chooser first).


## Transmission queue card

```yaml
type: custom:cul-max-queue-card
```

![Transmission queue card](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/queue-card.png)

Shows what is waiting for radio time: send budget and recovery per second,
estimated time until everything is out, the queued commands in plain words
and pending configuration per device. Single commands can be removed, pending
configuration of a device discarded. Read-only towards the radio.


## Pairing card

```yaml
type: custom:cul-max-pairing-card
```

![Pairing card](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/pairing-card.png)

Starts pairing (60 s, 2 or 5 min; gateway chooser with several CULs), shows a
countdown and lists every device that answered in this session – new or
already known – with a name suggested from type and area. Name, area and
optionally "link with the MAX! devices in the area" (group and links, for the
new device only) are saved in one step. Devices still belonging to another
central are listed with the hint to reset them.
