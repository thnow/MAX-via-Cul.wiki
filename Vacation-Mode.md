# Vacation mode

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Vacation mode

For time away the integration uses the MAX! thermostats' built-in vacation
mode: every thermostat receives the vacation temperature together with an end
time, holds that temperature and returns to its week program **on its own** at
the end time. This works even if Home Assistant or the CUL is down during the
vacation.

The CUL device provides:

| Entity | Meaning |
| --- | --- |
| Vacation mode (switch) | On = all paired thermostats and wall thermostats go on vacation, off = return early |
| Vacation: temperature | Temperature while away, default 16 °C |
| Vacation: return date and return time | Day and time of your return (default time 18:00) |
| Vacation: preheat | Thermostats return to their program this many hours earlier |

Behaviour:

- MAX! only supports full and half hours for the end time; it is rounded down
  to :00 or :30 (after subtracting the preheat time).
- Every thermostat acknowledges the command. The switch attributes show
  `confirmed`, `pending` or `failed` per device; unconfirmed devices are
  retried automatically. Wall thermostats are set first so they do not
  override their rooms with the week program.
- The integration remembers the state before the vacation. Thermostats that
  were in manual mode (or off) are set back to it afterwards; all others simply
  continue with their week program.
- Switch off = early return: all thermostats go back immediately.
- Changing the temperature or return time during a vacation re-sends it (e.g.
  to extend the vacation).
- Window contacts and external room sensors keep working during the vacation.
- The week profile card shows "Urlaub bis …" (vacation until …).

The easiest way is the bundled card (registered as a resource
automatically):

```yaml
type: custom:cul-max-vacation-card
```

| Before leaving | While away |
|---|---|
| ![Vacation card](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/vacation-card.png) | ![Vacation card while away](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/vacation-card-active.png) |

Normally it shows return date and time, temperature and preheat with a "start
vacation" button for the whole flat. During a vacation it shows the return
time, temperature, when the thermostats go back to their program and how many
confirmed, plus "change" and "end vacation".

For automations use `cul_max.start_vacation` (optional
`temperature`, `end`, `preheat_hours`, `entity_ids`, `areas`) and
`cul_max.end_vacation`:

```yaml
action: cul_max.start_vacation
data:
  temperature: 16
  end: "2026-12-27 18:00"
  preheat_hours: 2
```

With the standard send budget a whole flat takes one to two minutes; the
queue spreads the commands automatically.


## Room vacation

To lower just one room for a while (a guest room, a home office during the
holidays), tap the small airplane at the top of its week program card. Enter
return date, time and temperature and press "Starten" (start):

| Start | While the room is away |
|---|---|
| ![Room vacation form in the week program card](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/room-vacation-form.png) | ![Week program card while the room is away](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/room-vacation-active.png) |

- The thermostat holds the temperature and returns to its week program by
  itself, even if Home Assistant is down. The week program is not changed.
- "Beenden" (end) brings the room back early. The airplane opens the form again
  to change date or temperature.
- Every room has its own temperature and return time. Thermostats linked to
  those in the card (wall thermostat, other radiators) are included.
- As with the vacation mode, the end is rounded down to :00 or :30, and
  thermostats that were in manual mode are set back to it.
- Together with a vacation of the whole house: when the house leaves, a room
  that is away longer keeps its own vacation, otherwise the house takes over. A
  room that comes back while the house is still away joins the house vacation
  instead of heating up.
- Summer mode can only be started when no room is on vacation.
- `room_vacation: false` in the card configuration hides the airplane.

For automations:

```yaml
action: cul_max.start_room_vacation
data:
  areas: [guest_room]        # or entity_ids: [climate.guest_room]
  end: "2026-12-20 18:00"
  temperature: 17
```

`cul_max.end_room_vacation` with the same `areas` or `entity_ids` ends it
early. The climate entity shows a running room vacation in its attribute
`room_vacation`.
