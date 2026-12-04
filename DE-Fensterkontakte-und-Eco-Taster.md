# Fensterkontakte und Eco-Taster

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Fensterkontakte

Fuer echte und virtuelle MAX!-Fensterkontakte:

- `binary_sensor` fuer offen/geschlossen


## Externen Fensterkontakt auf virtuellen MAX!-Kontakt abbilden

Empfohlener Ablauf:

1. Virtuellen MAX!-Fensterkontakt anlegen oder einen bereits vorhandenen
   virtuellen Kontakt verwenden.
2. Den virtuellen Kontakt mit dem Zielraum verknuepfen, z. B. ueber
   `create_room_association`.
3. Den virtuellen Kontakt dem externen Sensor folgen lassen
   (`cul_max.set_virtual_contact_source`).

Beispiel fuer einen bestehenden virtuellen Kontakt `A00000` im Raum `Buero`:

```yaml
action: cul_max.create_room_association
data:
  room_name: Büro
  climate_entity_ids:
    - climate.thermostat_buro
  window_addresses:
    - A00000
  bidirectional: true
```

Danach den Kontakt dem externen Sensor folgen lassen:

```yaml
action: cul_max.set_virtual_contact_source
data:
  address: A00000
  source_entity_id: binary_sensor.sensor_2_contact
```

Ab jetzt folgt der Kontakt dem Sensor selbststaendig, eine Automation ist
nicht noetig. `create_virtual_shutter_contact` nimmt `source_entity_id` auch
gleich beim Anlegen. Mit leerem `source_entity_id` endet das Folgen.

- Quellen: `binary_sensor` und `input_boolean`. `on`/`open` gilt als offen,
  `off`/`closed` als geschlossen.
- Der Sensorzustand wird erst gelesen, wenn die vorige Uebertragung fertig
  ist. Schnelles Auf/Zu endet deshalb immer im Zustand, den der Sensor
  *jetzt* hat.
- `unavailable`/`unknown` (z. B. Zigbee-Sensor waehrend eines Neustarts)
  behalten den letzten Zustand.
- Jede Minute und etwa 2 Minuten nach dem Start wird der Kontakt mit
  dem Sensor verglichen; eine Aenderung, die waehrend eines Neustarts von
  Home Assistant oder einer CUL-Unterbrechung verpasst wurde, wird dann
  nachgeholt.
- Die Kontakt-Entity zeigt den Sensor im Attribut `source_entity`.

Wer trotzdem eine Automation nutzt (z. B. ein Kontakt fuer mehrere Sensoren):
`mode: queued` verwenden und den *aktuellen* Sensorzustand senden, nicht den
des Triggers. Mit `mode: single` geht ein „zu“, das waehrend des Sendens von
„auf“ kommt (ca. 1–2 s), verloren – das Thermostat bleibt dann in der
Fenster-offen-Temperatur:

```yaml
alias: Externer Fensterkontakt Büro -> MAX virtuell
mode: queued
triggers:
  - trigger: state
    entity_id: binary_sensor.sensor_2_contact
conditions:
  - condition: template
    value_template: "{{ states('binary_sensor.sensor_2_contact') in ['on', 'off'] }}"
actions:
  - action: cul_max.send_virtual_shutter_contact_state
    data:
      address: A00000
      is_open: "{{ is_state('binary_sensor.sensor_2_contact', 'on') }}"
```

Was du danach pruefen solltest:

- `Pairing State` des virtuellen Kontakts ist `virtual`
- `Peers` am Thermostat zeigen den virtuellen Kontakt
- `Peers` am virtuellen Kontakt zeigen das Thermostat
- Beim Oeffnen/Schliessen des externen Sensors reagiert das MAX!-Thermostat autonom
- Virtuelle Fensterkontakte werden im Sendepfad bewusst bevorzugt behandelt,
  damit solche Automationen nicht hinter laenger laufenden Wochenprofil- oder
  Konfigurationsqueues blockieren.

Typische Stolpersteine:

- `create_virtual_shutter_contact: true` nur verwenden, wenn der virtuelle
  Kontakt wirklich neu angelegt werden soll. Existiert die Adresse schon, kommt
  ein Fehler.
- Ein bereits vorhandener virtueller Kontakt wird bei
  `create_room_association` ueber `window_addresses`, `window_entity_ids` oder
  `window_device_names` eingebunden, nicht ueber
  `virtual_shutter_contact_address` allein.
- `virtual_shutter_contact_address` hat nur eine Wirkung zusammen mit
  `create_virtual_shutter_contact: true`.
- Wenn ein echter MAX!-Thermostat im Zielraum nur `discovered` und noch nicht
  `paired` ist, blockiert die Integration das Schreiben absichtlich.
- Bei Problemen zuerst `Peers`, `Pairing State`, `Config Pending` und
  `Communication` der beteiligten Geraete pruefen.


## Eco-Taster

Fuer jeden angelernten MAX! Eco-Taster gibt es eine Ereignis-Entitaet (z. B.
`event.eco_taster_flur_taste`) mit den Ereignissen `auto` und `eco`. Jeder
Tastendruck zaehlt genau einmal, auch wenn der Taster sein Telegramm wegen
eines verlorenen ACKs wiederholt. Die Batterie erscheint wie bei den anderen
Geraeten als Batterie-Sensor.

```yaml
triggers:
  - trigger: state
    entity_id: event.eco_taster_flur_taste
    attribute: event_type
    to: eco
actions:
  - action: cul_max.start_vacation
```

Zusaetzlich feuert jeder Tastendruck das HA-Ereignis `cul_max_push_button`
mit `address`, `name`, `button` (`auto`/`eco`) und `battery_low`. Ist der
Taster direkt mit Thermostaten verknuepft, schaltet er diese weiterhin selbst
per Funk; Home Assistant erfaehrt nur zusaetzlich davon.
