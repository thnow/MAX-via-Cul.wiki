# Radio budget and reliability

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Reliable Operation

- Sleeping devices may need to wake before configuration can be delivered.
- Window contacts can apply changes later; monitor `Config Pending`.
- Allow time for weekly schedules and room associations to complete.
- Test physical window contacts and temperature changes after major room changes.
- Do not operate two controllers with the same radio identity simultaneously.
- Let the serial command queue handle batches of writes.
- Monitor `Last Seen`, `Stale` and communication diagnostics.

### Radio budget and send order

- The CUL may only transmit 1 % of the time (`credit_10ms`, max. 900 = 9 s on
  a-culfw, +1 per second). Every packet to a sleeping thermostat needs a 1 s
  wake-up preamble and costs about 113 units. The integration reads the real
  value from culfw with `X`, waits when needed and resends after `LOVF`.
  Firmware with a larger budget is detected automatically.
- Commands are prioritized: target temperature and mode before configuration,
  both before time synchronization. Background traffic always leaves enough
  budget for one interactive command.
- Time synchronization sends one packet and waits for its ACK instead of
  blindly repeating several packets.
- If a device does not answer 3 commands in a row (empty battery, out of
  range), automatic traffic to it is braked: room sensor values, window contact
  states, week profile retries and time sync go out as a single packet without
  repeats, after 2, 4, 8, 16 and then every 30 minutes. A dead device then costs
  about 2 packets per hour instead of the whole budget. What you trigger
  yourself still goes out at once with all repeats. As soon as anything is
  received from the device, the brake ends. Meanwhile the *Communication*
  sensor shows "Not answering", the topology picture "not answering", and the
  log has a warning.
- On connect, culfw auto-ACK (`Za<own address>`) is enabled, so the CUL
  immediately acknowledges telegrams from window contacts and wall thermostats
  to the central and the devices do not repeat them.
- Other programs connected to the same CUL at the same time (for example FHEM
  or ioBroker) share this budget.

### Increased send budget (modified firmware)

> **Legal notice:** MAX! transmits on 868.3 MHz in an SRD band where a device
> may transmit at most 1 % of the time (EU rules for short range devices,
> ETSI EN 300 220; in Germany the general assignment by the Bundesnetzagentur).
> The limit applies throughout the EU, not only in Germany.
> A CULFW that allows more airtime does not respect this limit. Operating it is
> **not legal** and can disturb other radio users. The integration does not
> modify firmware, unlocks nothing and never sends more than the firmware
> itself permits.

The integration adapts to the budget reported by the CUL:

| Profile | Active when | Behaviour |
|---|---|---|
| `standard` | up to 1350 `credit_10ms` and recovery up to 1.5/s (stock a-culfw: 900, 1/s) | SetTemperature: 5 s ACK timeout, 4 retries; reserve for 1 interactive packet |
| `extended` | clearly larger budget or faster recovery | SetTemperature: 3 s ACK timeout, 6 retries; configuration and weekly schedule 2 more retries each; pending configuration retried after 10 s instead of 30 s (max. 120 s instead of 300 s); faster startup time sync; reserve for one interactive command including all retries |

The budget is queried with `X` on connect, when needed and every 5 minutes
(this does not use the radio). From consecutive values the integration
measures how fast the CUL regains budget. The diagnostic sensor `Send Budget`
on the `MAX! CUL` device shows the remaining send time in seconds (credit
divided by 100, whole seconds) and, as attributes, the maximum, recovery
rate, active profile and queue length. The raw value with 10 ms resolution is
shown by the queue card; as an attribute it wrote a new state to the database
with every transmission.

The extended profile mainly speeds up recovery from lost packets. Each packet
to a sleeping thermostat still needs its 1 s wake-up preamble, so weekly
schedules are not transferred much faster.

MAX! radio messages can be missed or acknowledged late. Initial setup,
pairing and bulk configuration may therefore take longer than expected.
Hardware tests depend on the specific CULFW firmware and device behaviour.
