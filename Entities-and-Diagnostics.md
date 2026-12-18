# Entities and diagnostics

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Thermostats

Radiator and wall thermostats expose:

- A `climate` entity for target temperature and HVAC mode.
- A "Valve opening" sensor in % (radiator thermostats only, with history).
- A "Measured temperature" sensor, e.g. as the temperature sensor of an area.
- `text` entities for weekly schedules.
- `number` entities for comfort, eco and window-open temperatures,
  window-open duration, temperature offset, minimum and maximum temperature, plus boost and valve
  values; *unknown* as long as this integration has not written the value (the
  device cannot report it).
- `Save Configuration` and `Discard Draft` buttons.
- An optional custom Lovelace card for weekly schedules.

Temperature changes preserve the current MAX! mode where possible. Changing
the target temperature in `auto` mode does not immediately force the device
into `manual` mode. The climate attributes `mode_detail` and
`mode_is_temporary` help distinguish normal weekly operation from temporary
overrides.

Feedback and display:

- A new target or mode is shown immediately. The `command_status` attribute
  reads `sending`, then `confirmed` once the device acknowledged it. The shown
  values then come from the thermostat's ACK (mode, valve, target), i.e. the
  real device state.
- If no acknowledgement arrives, `command_status` becomes `failed`,
  `command_error` gives the reason, the entity falls back to the last confirmed
  values and Home Assistant reports an error. `command_requested` describes the
  last command sent.
- `manual` at 4.5 °C is shown as HVAC mode `off`. Switching from `off` to
  `heat` uses the comfort temperature.
- Presets: `eco` and `comfort` set the thermostat to manual at its eco or
  comfort temperature (handy for schedulers that can only switch presets),
  `boost` starts boost, `none` returns to the weekly program. A thermostat in
  manual at exactly its eco or comfort temperature shows that preset.
  While the eco or comfort temperature is still unknown (the thermostat cannot
  report it), that preset is refused with a hint to set the value once on the
  device page.
- Changes made on a wall thermostat (knob, mode button) are applied directly
  from its `SetTemperature` telegram.
- Wall thermostats have a `select` **Display**: show the target or the actual
  temperature. The device reports which one is set.

Changes to the schedule and configuration entities are stored as drafts.
Press **Save Configuration** to send them to the device, or **Discard Draft**
to abandon the edits. Direct service calls provide another way to configure
devices.


## Diagnostics

Depending on device type, diagnostic entities include:

- `Last Seen`, `Last Ack` and `Last Command Success`
- `Last Time Sync`
- `Expected Week Profile Temperature` and `Week Profile Validation`
- `Retry Count` and communication status
- `Signal strength` in dBm: how well the CUL receives the device, the mean of
  its last 10 telegrams (attribute `last_telegram`: the latest one). Around
  -60 to -80 dBm is good; below -90 dBm telegrams get lost, and the device
  is marked in the topology picture. MAX! devices do not report how well they
  receive the CUL – a high `Retry Count` hints at that direction.
- `Stale`, indicating that a device has not been heard from for too long
- `Config Pending`, indicating undelivered configuration
- `Pairing State`

An integration-wide `Pairing Mode` binary sensor indicates whether the pairing
window is open. Its attributes include `pairing_until` and `remaining_seconds`.
The exact entity ID may vary; search for the integration's `Pairing Mode`
entity in Home Assistant.

Critical states also appear in device model labels, for example
`MAX! ShutterContact · discovered` or
`MAX! HeatingThermostat · pending config`.

Diagnostic attributes include:

| Area | Attributes |
| --- | --- |
| Associations | `group_id`, `linked_partners`, `peer_names`, `peer_labels`, `supported_partner_types` |
| Pairing | `is_paired`, `pairing_state` |
| Configuration | `pending_config`, `config_pending`, `last_command` |
| Time | `last_time_sync_at`, `last_reported_time` |
| Schedule | `expected_week_profile_temperature`, `week_profile_validation`, `week_profile_validation_reason`, `actual_target_temperature`, `temperature_delta_to_expected` |
| Window state | `window_open_active`, `open_window_partners`, `open_window_partner_names` |
| Pending queue | `pending_queue_type`, `pending_queue_length`, `pending_queue_current`, `pending_queue_attempts`, `pending_queue_last_error`, `pending_queue_next_attempt_at` |

Queue metadata shows the current step, retry attempts and next scheduled
attempt. Climate configuration queues continue processing in the background
when the initial attempt did not complete.


## Weekly schedule validation

`Week Profile Validation` is a best-effort diagnostic, not a readback of the
schedule stored on the device. It compares the known schedule with the current
target temperature, mode, window state and pending configuration.

| State | Meaning |
| --- | --- |
| `likely_applied` | The target temperature matches the expected schedule. |
| `pending` | Schedule or other climate configuration has not finished delivery. |
| `window_open` | An associated window contact is open. |
| `manual_override`, `temporary_override`, `boost` | The device is currently operating outside its normal weekly schedule. |
| `mismatch` | The expected and actual target temperatures differ. |
| `unknown` | There is not enough information to assess the schedule. |

Pairing states have these meanings:

- `paired`: Paired through this integration's pairing process.
- `discovered`: Seen over radio but not yet paired through this integration;
  common after migration from a Cube or another controller.
- `virtual`: A virtual device created by the integration.
