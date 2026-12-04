# Installation and setup

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Supported Devices

- MAX! heating thermostat
- MAX! heating thermostat+
- MAX! wall thermostat
- MAX! shutter contact
- MAX! push button (Eco Taster): presses arrive as an event entity
- Virtual MAX! shutter contacts created by this integration


## Requirements

- Home Assistant 2026.11 or newer
- A CUL or CUNO flashed with CULFW, or a MAX! Cube flashed with
  [a-culfw](https://github.com/heliflieger/a-culfw) – a Cube with its original firmware does not work
- Connected via TCP (commonly port `2323`) or as a USB stick (e.g. CUL,
  nanoCUL; typically 38400 baud)
- CULFW support for MAX!/MORITZ mode
- Several CULs are supported, each as its own integration entry

Before installing the integration, make sure Home Assistant can reach the
CUL/CUNO host and port from inside your Home Assistant environment.


## Installation

### HACS

1. Open HACS.
2. Open the three-dot menu and choose **Custom repositories**.
3. Add this repository URL:

   ```text
   https://github.com/thnow/MAX-via-Cul
   ```

4. Select category **Integration**.
5. Install **MAX! via CUL**.
6. Restart Home Assistant.
7. Add the integration from **Settings > Devices & services > Add integration**.

The My Home Assistant badge above opens the HACS custom repository dialog
directly when your Home Assistant instance supports it.

### Manual

1. Copy `custom_components/cul_max` into your Home Assistant configuration
   directory so the final path is `custom_components/cul_max`.
2. Restart Home Assistant.
3. Add **MAX! via CUL** from **Settings > Devices & services > Add integration**.


## Quick Start

New to MAX! in Home Assistant? These steps get you from zero to a working
heating dashboard. Each step links to the details further down.

1. **Install** the integration through HACS (see [Installation](#installation))
   and restart Home Assistant.
2. **Add the integration:** *Settings > Devices & services > Add integration >
   MAX! via CUL*. Choose network or USB and keep the proposed MAX! address
   (see [First Setup](#first-setup)).
3. **Add the cards to a dashboard.** The [recommended dashboard](Dashboard-Cards#recommended-dashboard)
   below is ready to paste: pairing, vacation, transmission queue and one week
   program card per room.
4. **Pair your devices** with the pairing card: press *Anlernen starten*, then
   put the device into pairing mode (radiator thermostat: hold *Boost* for about
   3 s). The device appears in the card – give it a name and an area, tick
   *mit den MAX!-Geräten im Bereich verknüpfen* (link with the area's MAX!
   devices) and press *Übernehmen*. Repeat for every device of the room.
5. **Check the week program** in the week program card and adjust it if
   needed. The program runs on the thermostat itself, also when Home Assistant
   is down.
6. Optional: let a radiator thermostat [regulate on a room thermometer](Common-Workflows#regulate-on-a-room-thermometer),
   and use the [vacation card](Common-Workflows#lower-the-heating-while-you-are-away) when you leave.

Devices that were paired with a MAX! Cube before must be **reset** first – they
remember their old central. The reset steps per device type are in the
[extended guide](Home).

### Words used here

| Term | Meaning |
| --- | --- |
| CUL / CUNO | A small 868 MHz radio stick or network box. With the CULFW firmware it speaks the MAX! radio protocol. A MAX! Cube flashed with a-culfw is one too. |
| Central | The device the MAX! components are paired with – the old Cube, now this integration. |
| Week program | The schedule stored on each thermostat (up to 13 switching points per day). |
| Link / group | Direct radio relations between devices of one room: a window contact lowers the radiators, a wall thermostat controls them – without Home Assistant in between. |
| Send budget | The CUL may only transmit 1 % of the time. Large changes (e.g. week programs for a whole flat) are queued and take a few minutes. |


## First Setup

The config flow first asks how the CUL is connected:

- **Network:** host name or IP address and TCP port, usually `2323`
- **USB stick / serial:** the serial device (prefer the stable name below
  `/dev/serial/by-id/`) and the baud rate, usually `38400`. Running Home
  Assistant OS in a VM (e.g. Proxmox)? Pass the stick through and reboot the VM
  from the hypervisor, see the [extended guide](Home).

Then it asks for the **own MAX! address** of the integration (6-digit hex,
default `123456`). Keep the proposal unless you run several CULs – each needs
its own address, and setup proposes a free one.

If you are replacing an existing MAX! Cube setup, reset the devices and pair
them again cleanly. MAX! devices remember their paired controller.


## Setup

You need a CUL/CUNO running CULFW with MAX!/MORITZ support or a MAX! Cube
flashed with [a-culfw](https://github.com/heliflieger/a-culfw) (a Cube with its original firmware does not work) and the `cul_max` custom integration installed
in Home Assistant 2026.11 or newer.

The configuration flow first asks how the CUL is connected:

- **Network:** host name or IP address and TCP port (typically `2323`).
- **USB stick / serial:** the serial device (prefer the stable name below
  `/dev/serial/by-id/`) and baud rate (38400 for a CUL); setup checks that a
  CULFW answers. If Home Assistant OS runs in a VM (e.g. Proxmox), pass the
  stick through to the VM and **reboot the VM from the virtualization
  platform** (e.g. Proxmox) so it shows up below `/dev/serial/by-id/` –
  rebooting from within Home Assistant is not enough. Tested with a busware CUL868 (original CULFW 1.58,
  also via Proxmox USB passthrough).

It also asks for the integration's own MAX! radio address (default `123456`).

**Several CULs:** add each CUL as its own entry; setup proposes a free MAX!
address. Every CUL keeps its own device list. Services are routed to the CUL
that owns the device. Services without a device (`start_pairing`, `sync_time`,
`export_topology` …) take a `gateway` field, and every CUL device page has a
"Pairing" switch (on = pairing window open, off = stop early). Time sync,
wake-up and vacation without a gateway apply to all CULs.

Several CULs (e.g. several Cubes with a-culfw in a large house) work side by
side, not as repeaters: each CUL controls the devices it paired, so best the
ones within its radio range. Keep the devices of one room (thermostats, wall
thermostat, window contacts) on the same CUL, because links and groups are set
up within one CUL.

**Removing a device:** choose "Delete device" on the MAX! device page. Reset
the device first if it will be used with another central.

When replacing an existing MAX! setup, consider reusing the old Cube's radio
identity or resetting and pairing the devices again. Devices remember their
paired controller. Do not run two controllers with the same radio identity
at the same time.
