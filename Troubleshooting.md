# Troubleshooting

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Troubleshooting

### Integration cannot connect

- Verify the CUL/CUNO IP address and TCP port.
- Check that the port is reachable from the Home Assistant host/container.
- Make sure no other application exclusively owns the CUL connection.

### Pairing does not finish

- Start `cul_max.start_pairing` before putting the device into pairing mode.
- Move the device closer to the CUL/CUNO for the first pairing attempt.
- Reset the MAX! device if it was previously paired with another controller.
- Check Home Assistant logs for `cul_max` messages.

### Device state looks old

MAX! devices are battery powered and do not all report continuously. The
integration exposes `last_seen`, `stale`, `last_ack`, retry and pending-config
diagnostics to make this visible.

### Commands take long to apply

Every packet to a sleeping thermostat uses a 1 s wake-up preamble, and the CUL
may only transmit 1 % of the time. The integration reads the real budget from
culfw, prioritizes target-temperature changes over background traffic and
shows progress in the climate attribute `command_status`
(`sending`/`confirmed`/`failed`). Log lines starting with `CUL credit pacing`
show when the budget is exhausted. Make sure no other program (FHEM, ioBroker)
is sending through the same CUL.

### Week profile seems shifted

Use `cul_max.sync_time` for thermostats and wall thermostats. Then verify the
profile again.

### A device says it is still paired with another central

The device still belongs to an old Cube or another controller and ignores this
integration. Reset it (steps in the
[extended guide](Home))
and pair it again.

### A card is missing or looks old after an update

Reload the browser without cache (Ctrl+F5, or pull down in the companion
app). In Lovelace YAML mode, add the resources manually as `module`, e.g.
`/cul-max/cul-max-week-profile-card.js`.

### The card says "Weicht vom Plan ab" (deviates from the schedule)

The thermostat runs a different temperature than its week program, e.g. after
someone turned the knob. It returns to the program at the next switching
point; *Zurück zum Plan* in the card does it right away.


## Known Limitations

- This is a local custom integration, not an official Home Assistant core integration.
- It needs a CUL/CUNO (network or USB) with CULFW, or a MAX! Cube flashed
  with a-culfw; a Cube with its original eQ-3 firmware is not supported.
- It intentionally avoids aggressive wake-up polling to reduce radio traffic and battery drain.
- MAX! radio is not perfectly reliable. Some radio messages can be missed or
  acknowledged late, and larger setup operations can take a while when many
  protocol messages have to be sent. This is a limitation of the MAX!/CUL radio
  design rather than a plugin bug. It normally has little impact on daily
  operation, but it can make initial setup, pairing and bulk configuration feel
  slow or occasionally flaky.
- If you already have a working MAX! Cube setup, plan migration carefully because paired devices remember their controller.
