# External room sensor

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## External room sensor (virtual wall thermostat)

A radiator thermostat behind a curtain or close to the hot radiator measures
too high and regulates poorly. Instead of an offset it can regulate on any
temperature sensor in Home Assistant. This is **per thermostat and off by
default**.

![Choosing a room sensor](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/room-sensor.png)

Enable it in the week profile card ("Regelung nach" → *ändern* → choose a
sensor; sensors in the same area are listed first) or with the service:

```yaml
action: cul_max.set_external_temperature_sensor
data:
  entity_id: climate.kids_room
  sensor_entity_id: sensor.kids_room_temperature  # empty = own sensor
```

Every room sensor gets its own virtual wall thermostat (thermostats with the
same sensor share one; the first is own address + 1, e.g. `123457`, further
ones get addresses from `A00000`), because a thermostat takes over every
telegram of its wall thermostat, even one addressed to another thermostat. Only
telegrams to the first one are acknowledged by the CUL itself; turning the knob
of a thermostat in another room makes it repeat its message a few times
(harmless). The integration links the thermostat with its virtual wall thermostat and sends `WallThermostatControl` with current and
target temperature like a real wall thermostat, on changes of 0.5 K or more (at most
every 3 min, 5 min with the standard send budget – every message wakes the
thermostat), on a new target and periodically (every 8 min with an extended send budget, 20 min
otherwise); each message must be acknowledged. A falling temperature is sent in
steps of at most 1 °C, so that the thermostat does not take a sharp drop for an
open window; after airing it therefore lags a few minutes behind. The week program stays on the
thermostat: the target sent is the profile value unless it was changed (Home
Assistant or the knob) after the current profile segment began; the window-open
temperature is never sent as target. If the sensor is unavailable or its value
is older than 8 hours nothing is sent and the thermostat falls back to its own
sensor (many sensors, e.g. Zigbee thermometers, only report on change, so the
last value stays valid while the room temperature is steady). The
climate entity exposes `external_temperature_sensor`, `external_temperature`,
`external_temperature_status` and the last confirmation time. Radiator
thermostats only; use it where needed, it costs radio budget.
