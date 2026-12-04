# Pairing and reset

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Pairing Devices

The easiest way is the **pairing card** (`custom:cul-max-pairing-card`, see
[Recommended dashboard](Dashboard-Cards#recommended-dashboard)). Alternatively switch on
*Anlernen* (pairing) on the CUL device page or call `cul_max.start_pairing`;
then name the device and assign its area on its device page.

Put the device into pairing mode while the window is open:

- Heating thermostat: hold the Boost button for about 3 seconds.
- Shutter contact: hold the button until the LED starts blinking.
- Wall thermostat: reset or enter pairing mode from the device menu, depending on firmware.

Detailed reset and pairing notes are in
[the extended English guide](Home)
and [the German guide](DE-Startseite).


## Reset and Pairing

Before pairing any device:

1. Open the pairing window – easiest with the [pairing card](Dashboard-Cards#pairing-card),
   otherwise with the "Pairing" switch on the CUL device page or
   `cul_max.start_pairing`.
2. Put the device into pairing mode.

The card lists every device found right away and lets you set name, area and
room links in one step.

These procedures are a practical reference for common MAX! models. Wall
thermostat behaviour can vary by firmware version.

### Radiator thermostat

To reset:

1. Remove the battery.
2. Hold all three buttons simultaneously.
3. Reinsert the battery while holding the buttons.
4. Wait until `res` appears on the display.

To pair:

1. Start pairing in Home Assistant.
2. Hold the thermostat's Boost button for approximately three seconds.
3. The display counts down from `30` to `0`.
4. The thermostat should pair during this countdown.

### Window contact

To reset:

1. Remove the battery.
2. Hold the button.
3. Reinsert the battery while holding the button.
4. Keep holding it while the LED lights continuously.
5. Release the button when the LED starts blinking.

To pair:

1. Start pairing in Home Assistant.
2. Hold the contact's button for approximately three seconds.
3. The LED starts blinking and the contact should pair.

### Still paired with another controller

A MAX! device knows exactly one controller. If it was paired with a MAX! Cube
and never reset, it keeps reporting there, ignores configuration from Home
Assistant and repeats every message because the old controller does not
answer. Linked thermostats often still react, so this is easy to miss. Pairing
again without a reset is not enough: the device then asks its old controller.

The integration detects telegrams from a known device to an unknown address
when the device has not reported to this controller for two days. It then
raises a repair issue ("… is still paired with another controller"), sets
`Pairing State` to `paired_elsewhere` (climate attribute
`paired_elsewhere_central` names the address) and the week profile card shows
a notice. Fix: factory reset the device and pair it again; its name, links and
stored data are kept. The notice disappears once the device reports here.

### Wall thermostat

To reset:

1. Remove both batteries and wait for a while.
2. Hold the Moon, Boost/OK and Minus buttons simultaneously.
3. Reinsert the batteries while holding the buttons.
4. A version number briefly appears, followed by `res`.

Some devices require several attempts. On some firmware versions, holding
`Mode/Menu` opens a menu where you can select `res` directly.

To pair:

1. Start pairing in Home Assistant.
2. Put the wall thermostat into pairing mode.
3. After a reset, you may need to set its time once.
4. Following successful pairing, the integration normally sends the time
   and other basic configuration automatically.
