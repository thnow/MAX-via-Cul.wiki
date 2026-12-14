# Topology, backup and migration

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Device pages and topology

- Every MAX! device is "connected via" the *MAX! CUL* device, whose page lists
  all devices with their area.
- All entities have translated names (German/English); entity IDs are kept.
- Comfort, eco and window-open values apply automatically after 5 seconds; no
  save button needed.
- The former per-day text editors and the save/discard buttons are disabled by
  default (the week profile card replaces them); existing installations
  disable them once and they can be re-enabled in the entity settings.
- *Download diagnostics* is available for the integration and each device.

### Topology picture

The *MAX! CUL* device has an image entity **Topology**: all rooms (Home
Assistant areas) with wall thermostats, radiator thermostats and window
contacts. Lines show the links stored on the devices, dashed frames virtual
devices, green an external room sensor. Red marks things to act on: links into
another room (often a wrong area), "paired with another controller", no
contact, low battery or pending configuration. Virtual devices without an area
are shown in the room of their linked thermostat. Every device also shows its
MAX! address and serial number.

On a dashboard the card `custom:cul-max-topology-card` shows the picture; a
click on it or on "Open in new tab" opens it in full size in a new browser
tab, where it is readable and can be zoomed freely.

```yaml
type: custom:cul-max-topology-card
# entity: image.max_cul_topology   # optional, otherwise all CULs
```

![Topology](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/topology.png)


## Back up and restore the topology

The file must be a `.json` file in the Home Assistant configuration directory
(subfolders are fine, hidden folders such as `.storage` are not) or in a
directory listed in `allowlist_external_dirs`. Export and import are
admin-only.

Export:

```yaml
action: cul_max.export_topology
data:
  path: backups/cul_max_topology.json
```

Import:

```yaml
action: cul_max.import_topology
data:
  path: backups/cul_max_topology.json
  create_virtual_devices: true
  update_names: true
  apply_group_ids: true
  apply_links: true
  apply_week_profiles: true
```


## Clean up after migration

After migration, devices may initially appear as `discovered`, and old device
or entity registry entries may remain.

1. Reset and pair affected devices if necessary.
2. Check that their pairing state is `paired`.
3. Preview cleanup candidates before removing old entries.

Preview:

```yaml
action: cul_max.cleanup_superseded_devices
data:
  dry_run: true
```

The response lists candidates directly, without requiring more verbose global
logging.

Remove superseded devices and their registry entries:

```yaml
action: cul_max.cleanup_superseded_devices
data:
  dry_run: false
  remove_registry_entries: true
```

To also remove old devices that are only marked `discovered`, add
`remove_discovered_devices: true`. This expands the cleanup beyond superseded
devices, so review the candidates with that option in a dry run first.


## Export Format and Restore Behaviour

The JSON export includes known devices, addresses, types, display names,
group IDs, link partners, weekly schedules as hex and readable daily lines,
virtual contacts and the last known device state.

Import updates existing devices and can create missing virtual contacts. It
can restore groups, links and schedules, but does not automatically create
unknown physical devices or remove additional existing links. It restores the
known topology rather than performing an exact replacement of all state.
