# Services und Beispiele

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Services

Die Services koennen direkt aus Home Assistant aufgerufen werden. Die komplette Feldbeschreibung liegt in [services.yaml](https://github.com/thnow/MAX-via-Cul/blob/main/custom_components/cul_max/services.yaml).

Viele der operativen Services liefern in den Entwicklerwerkzeugen inzwischen
auch direkt eine Service-Response zurueck, zum Beispiel fuer Topologie-Import,
Raum-Assoziationen, Zeit-Sync oder Cleanup-Dry-Runs. Damit lassen sich
Ergebnisse oft direkt pruefen, ohne erst ins Log schauen zu muessen.

`cul_max.start_pairing` unterstuetzt optional `duration` in Sekunden. Damit kann das Anlernfenster fuer groessere Wohnungen oder schrittweises Anlernen bewusst laenger offen bleiben.

`cul_max.sync_time` sendet die aktuelle lokale Uhrzeit an einzelne oder alle
bekannten Thermostate und Wandthermostate. Das ist besonders dann sinnvoll,
wenn Wochenprogramme offensichtlich nicht zum aktuellen Wochentag oder zur
Uhrzeit passen.

`cul_max.set_desired_temperature` erlaubt bewusstes Setzen von Sollwerten im
Stil von FHEM/MAX!: `auto`, `manual`, `boost` oder temporaer bis zu einem
`until`-Zeitpunkt. Damit lassen sich Tests und Fehlersuche deutlich sauberer
durchfuehren als mit reinem `climate.set_temperature`, wenn ein Thermostat
gerade nicht klar zwischen Wochenprogramm und temporaerem Override zu
unterscheiden scheint.

### Pairing bequem vom Handy starten

Am bequemsten mit der [Karte zum Anlernen](DE-Dashboard-Karten#karte-zum-anlernen) oder dem
Schalter „Anlernen“ auf der CUL-Geraeteseite (auch als Kachel im Dashboard
nutzbar). Fuer Automationen oder einen eigenen Knopf:

```yaml
type: button
name: MAX Pairing
icon: mdi:link-variant-plus
tap_action:
  action: perform-action
  perform_action: cul_max.start_pairing
  data:
    duration: 60
```

### Uhrzeit der Thermostate pruefen und synchronisieren

MAX!-Wochenprogramme laufen auf den Geraeten selbst. Wenn ein Thermostat die
falsche Uhrzeit oder den falschen Wochentag kennt, wirkt das in Home Assistant
oft so, als sei das Wochenprofil fehlerhaft, obwohl in Wirklichkeit nur die
Geraeteuhr nicht stimmt.

Zur Kontrolle helfen vor allem diese Diagnosewerte:

- `Last Time Sync`
- `last_reported_time`

Zum manuellen Nachziehen der Uhrzeit:

```yaml
action: cul_max.sync_time
data:
  entity_id: climate.thermostat_kinderzimmer
```

Oder fuer alle gepairten MAX!-Thermostate und Wandthermostate gleichzeitig:

```yaml
action: cul_max.sync_time
data: {}
```

Hinweise:

- Nach dem Pairing versucht die Integration bereits, die Uhrzeit an
  Thermostate und Wandthermostate zu senden.
- Zusaetzlich verteilt die Integration die Climate-Geraete auf 12 stundenweise
  Time-Slots und sendet im Hintergrund einen sparsamen periodischen Zeitabgleich.
- Bei auffaelligem Wochenprogramm-Verhalten lohnt sich trotzdem ein
  expliziter Zeitabgleich.
- Gerade nach Migrationen von Cube, FHEM oder Homegear kann eine falsche
  Geraeteuhr leicht uebersehen werden.

Mit Script als Zwischenschritt:

```yaml
type: button
name: MAX Pairing
icon: mdi:link-variant-plus
tap_action:
  action: perform-action
  perform_action: script.cul_max_pairing_60s
```

Fuer groessere Wohnungen oder wenn man mit dem Telefon zum Geraet laufen muss,
sind `90` oder `120` Sekunden oft entspannter.

Passende Statusanzeige fuer das Dashboard:

```yaml
type: tile
entity: binary_sensor.max_via_cul_pairing_mode
name: MAX Pairing
```

Die Diagnose-Entitaet `Pairing Mode` zeigt, ob das Anlernfenster gerade offen
ist. In den Attributen stehen ausserdem `pairing_until` und
`remaining_seconds`.

Hinweise:

- Die genaue `entity_id` der Pairing-Status-Entitaet kann je nach bestehendem
  Bestand leicht abweichen. Im Zweifelsfall in Home Assistant nach `Pairing Mode`
  der Integration `cul_max` suchen.
- Ein laufendes Pairing-Fenster ist integrationsweit, nicht pro Geraet.
- Wer sehr oft testet, sollte die Dauer nicht unnoetig hoch ansetzen, um
  versehentliche Anlernvorgaenge zu vermeiden.

### Grundfunktionen

- `cul_max.start_pairing`
- `cul_max.set_device_name`
- `cul_max.wake_thermostats`
- `cul_max.set_temperature_config`
- `cul_max.set_valve_config`
- `cul_max.set_week_profile`
- `cul_max.set_week_profile_days`

Hinweis zu `wake_thermostats`:
Der Dienst ist bewusst nur manuell gedacht. MAX!-WakeUp haelt den Empfaenger des
Geraets offen und erhoeht bei haeufiger Nutzung Batterieverbrauch und Funklast.
Die Integration fuehrt deshalb kein periodisches WakeUp-Polling im Hintergrund
mehr aus.

### On-Device-Assoziationen

- `cul_max.set_group_id`
- `cul_max.remove_group_id`
- `cul_max.add_link_partner`
- `cul_max.remove_link_partner`
- `cul_max.associate_devices`
- `cul_max.deassociate_devices`

### Virtuelle Fensterkontakte

- `cul_max.create_virtual_shutter_contact`
- `cul_max.set_virtual_contact_source`
- `cul_max.delete_virtual_device`
- `cul_max.send_virtual_shutter_contact_state`

Ein virtueller Kontakt verhaelt sich wie ein echter MAX!-Fensterkontakt:

- Der Zustand geht direkt an jedes verknuepfte Thermostat (mit dessen
  Gruppen-ID, wie bei FHEMs `fakeSC`) und muss von ihm bestaetigt werden.
  Fehlt das ACK, wird wiederholt. Das ACK enthaelt den neuen Zustand des
  Thermostats, die Climate-Entitaet zeigt also sofort, ob es die
  Fenster-offen-Temperatur uebernommen oder verlassen hat.
- Schnelles Auf/Zu wird der Reihe nach zugestellt und jeweils bestaetigt.
- Ein Zustand wird gesendet, bis der Thermostat ihn bestaetigt:
  Unbestaetigte Zustellungen werden mit wachsendem Abstand (60 s bis 50 min)
  wiederholt, auch nach einem Neustart. Ein verlorenes Telegramm kann ein
  Thermostat so nicht dauerhaft in der Fenster-offen-Temperatur festhalten.
  Ein bestaetigter Zustand wird nicht wiederholt: Im Automatikmodus versteht
  der Thermostat jedes „geschlossen“ als „Fenster wurde geschlossen“ und
  kehrt zum Wochenprogramm zurueck – eine voruebergehende Aenderung waere weg.
- Diese Wiederholungen laufen als Hintergrundverkehr: Sie lassen die Reserve
  fuer Bedienbefehle unangetastet und wiederholen hoechstens 2 Mal. Ein
  Thermostat, das nicht mehr antwortet, kann so nicht das Sendebudget aller
  anderen Geraete aufbrauchen. Ein echtes Auf/Zu geht immer vor und ersetzt
  eine noch wartende Wiederholung.
- Ein ACK des Thermostats beendet auch einen Kommunikationsfehler, der am
  Thermostat selbst angezeigt wird.
- Der Dienst liefert `confirmed: true`, wenn alle verknuepften Thermostate
  bestaetigt haben.
- Ohne verknuepftes Thermostat wird wie bisher einmalig an die Zentrale
  gesendet.

`cul_max.remove_link_partner` kann mit `partner_type` auch eine Verknuepfung zu
einem Geraet entfernen, das die Integration nicht kennt (z. B. ein nicht mehr
vorhandenes Thermostat). Das setzt voraus, dass das Geraet an dieser Zentrale
angemeldet ist (siehe „Noch an einer anderen Zentrale angemeldet“).

```yaml
action: cul_max.remove_link_partner
data:
  address: 1A2B3C          # Geraet mit der veralteten Verknuepfung
  partner_address: 0E0000  # unbekannte Partneradresse
  partner_type: 1          # 1 = Heizkoerperthermostat
```

### Komfortdienste fuer ganze Raeume

- `cul_max.create_room_association`
- `cul_max.delete_room_association`
- `cul_max.rebuild_room_association`

### Backup und Restore

- `cul_max.export_topology`
- `cul_max.import_topology`
- `cul_max.cleanup_superseded_devices`

### Service-Empfehlung

Im Alltag reichen meist die Komfortdienste:

- `create_room_association`
- `delete_room_association`
- `rebuild_room_association`
- `set_virtual_contact_source`
- `send_virtual_shutter_contact_state`

Die Low-Level-Dienste bleiben bewusst erhalten, weil sie beim Reparieren,
Migrieren und Debuggen sehr hilfreich sind:

- `set_temperature_config`
- `set_group_id`
- `remove_group_id`
- `add_link_partner`
- `remove_link_partner`
- `associate_devices`
- `deassociate_devices`
- `cleanup_superseded_devices`

Der aktuelle Stand der Integration nutzt alle registrierten Services noch
sinnvoll; es gibt derzeit keine veralteten Leichen-Services.


## Komfort-, Nacht- und Fenster-offen-Temperatur

MAX! kennt diese Werte auch aus FHEM und Homegear als echte
Geraetekonfiguration:

- `comfortTemperature` = Tag-/Komforttemperatur
- `ecoTemperature` = Nacht-/Absenktemperatur
- `windowOpenTemperature` = Zieltemperatur bei offenem Fenster
- `windowOpenDuration` = Dauer der Fenster-offen-Absenkung
- dazu Temperatur-Offset sowie Minimal- und Maximaltemperatur

In Home Assistant erscheinen sie als `number`-Entitaeten am Thermostat.
Alternativ kann alles gesammelt ueber den Service gesetzt werden:

```yaml
service: cul_max.set_temperature_config
data:
  entity_id: climate.thermostat_bad
  comfort_temperature: 21.0
  eco_temperature: 17.0
  window_open_temperature: 12.0
  window_open_duration: 15
```

Hinweis:
Die `text`- und `number`-Entitaeten senden Aenderungen nicht mehr sofort. Sie
landen zuerst als Entwurf im UI und werden erst ueber den Button
`Save Configuration` wirklich aufs Geraet geschrieben. Mit `Discard Draft`
laesst sich ein angefangener Entwurf wieder verwerfen.

### Unbekannte Werte

Ein MAX!-Thermostat kann seine Einstellungen nicht melden, und das Telegramm
(ConfigTemperatures) enthaelt immer alle sieben Werte: Komfort, Eco,
Fenster-offen-Temperatur und -Dauer, Temperatur-Offset, Minimal- und
Maximaltemperatur. Wer einen Wert aendert, schreibt also auch die anderen.

- Werte, die diese Integration noch nicht geschrieben hat, zeigt HA als
  *unbekannt*, z. B. nach dem Anlernen. Geratene Werte werden nie gesendet.
- Eine Aenderung auf der Geraeteseite wartet, solange andere Werte unbekannt
  sind; ein Hinweis unter *Einstellungen > System > Reparaturen* nennt sie.
  **Beheben** in diesem Hinweis sendet die Aenderung mit den
  Werkseinstellungen fuer die unbekannten Werte (nach einer Rueckfrage, die
  sie auflistet) – passend fuer Geraete, die noch mit Werkseinstellungen
  laufen. Oder man setzt sie selbst; dann geht die Aenderung raus und der
  Hinweis verschwindet. *Entwurf verwerfen* verwirft die Aenderung.
- Der Dienst lehnt einen Aufruf ab, der unbekannte Werte weglaesst, und nennt
  sie: beim ersten Mal alle angeben, danach reichen einzelne Werte.

```yaml
service: cul_max.set_temperature_config
data:
  entity_id: climate.thermostat_bad
  comfort_temperature: 21.0
  eco_temperature: 17.0
  window_open_temperature: 12.0
  window_open_duration: 15
  measurement_offset: 0.0
  minimum_temperature: 4.5
  maximum_temperature: 30.5
```

> **Vom MAX! Cube umgezogen?** Geraete, die vor Version 0.6.20 angelernt
> wurden, behalten die bisher gespeicherten Werte als bekannt – meist die
> Werkseinstellungen nach dem Reset (wie oben) oder das, was hier eingestellt
> wurde. Wer in der Cube-Software etwas geaendert und das Geraet nicht
> zurueckgesetzt hat, setzt bei jedem Thermostat einmal alle Werte.


## Boost-Dauer und Ventileinstellungen

Wie in der Original-MAX!-Software laesst sich pro Thermostat einstellen,
was die Boost-Taste macht, und bei Heizkoerperthermostaten dazu Entkalkung und Ventilgrenzen
(FHEM: `boostDuration`, `boostValveposition`, `decalcification`,
`maxValveSetting`, `valveOffset`). Am Thermostat gibt es dafuer:

- `select` **Boost-Dauer**: 0 (aus), 5, 10, 15, 20, 25, 30 oder 60 Minuten.
  Andere Werte (z. B. 3 Minuten) kennt das MAX!-Protokoll nicht.
- `number` **Boost-Ventiloeffnung**: 0–100 % in 5er-Schritten.
- Nur Heizkoerperthermostate: `select` **Entkalkung: Wochentag**, `number`
  **Entkalkung: Uhrzeit**, **Maximale Ventiloeffnung** und **Ventil-Offset**.

Dasselbe per Dienst:

```yaml
action: cul_max.set_valve_config
data:
  entity_id: climate.thermostat_wohnzimmer
  boost_duration: 15
  boost_valve_position: 80
  decalcification_day: saturday
  decalcification_hour: 12
  max_valve_setting: 100
  valve_offset: 0
```

Wichtig:

- Alle sechs Werte stehen in *einem* Telegramm (ConfigValve) und werden immer
  zusammen geschrieben. Das Thermostat kann sie nicht zurueckmelden. Werte,
  die nie hier gesetzt wurden, zeigt HA als *unbekannt*, und wie bei den
  Temperaturen wartet eine Aenderung, bis sie angegeben sind (siehe
  [Unbekannte Werte](#unbekannte-werte)). Werkseinstellungen: Boost 5 min /
  80 %, Entkalkung Samstag 12 Uhr, maximal 100 %, Offset 0 %.
- Ein Wandthermostat hat nur die beiden Boost-Werte; sie bestimmen seinen
  eigenen Countdown. Jedes verknuepfte Heizkoerperthermostat nutzt seine eigene
  Boost-Dauer. Deshalb an allen Thermostaten eines Raums dieselbe Dauer
  einstellen, sonst beendet das Wandthermostat den Boost frueher oder spaeter
  als die Heizkoerper.
- Mehrere Aenderungen kurz hintereinander (z. B. Dauer und Ventiloeffnung)
  gehen nach 5 s als ein Telegramm raus. Gespeichert wird erst nach der
  Bestaetigung des Thermostats.
- Die Werte stehen auch als Attribute am Climate-Entity (`boost_duration_min`,
  `boost_valve_position`, `decalcification_day`, …).

Wichtiger Praxis-Hinweis zu Wochenprofilen:

- Das Schreiben von Wochenprofilen kann bei MAX! deutlich laenger dauern als
  einzelne Solltemperatur- oder Gruppenkommandos.
- Ursache sind die alte Funktechnik, das Protokoll selbst und die
  regulatorischen Funkgrenzen im 868-MHz-Band.
- Ein Wochenprofil besteht intern aus mehreren einzelnen Funkpaketen pro Tag
  und wird deshalb nicht immer "sofort" sichtbar vollstaendig uebertragen.
- Gerade auf Setups mit vielen Geraeten oder wenig Funkruhe kann es daher
  voellig normal sein, dass ein Profil schrittweise eingespielt wird und
  `Config Pending` zwischenzeitlich noch aktiv bleibt.
- Das ist kein grundsaetzliches Problem der Geraete: MAX! ist alte, aber
  alltagstaugliche Technik, und gerade deshalb auf dem Gebrauchtmarkt oft
  sehr attraktiv.

Wichtiger Praxis-Hinweis fuer Raeume mit Wandthermostat:

- Das Wochenprogramm sollte in solchen Raeumen in der Regel nur auf das
  Wandthermostat geschrieben werden.
- Die Verteilung auf die zugeordneten Heizkoerperthermostate uebernimmt MAX!
  intern innerhalb der Raumkopplung.
- Es ist normalerweise nicht noetig, dasselbe Wochenprogramm zusaetzlich noch
  einzeln auf alle Heizkoerperthermostate zu schreiben.


## Kompletten Raum aufbauen

```yaml
service: cul_max.create_room_association
data:
  room_name: Kueche
  climate_device_names:
    - Wandthermostat Kueche
    - Heizung Kueche Links
    - Heizung Kueche Rechts
  create_virtual_shutter_contact: true
  virtual_shutter_contact_name: Virtueller Fensterkontakt Kueche
  bidirectional: true
```

Wichtiger Praxis-Hinweis:

- Gerade bei Raeumen mit mehreren Fensterkontakten, Heizkoerperthermostaten
  oder Wandthermostaten kann die Kopplung zeitversetzt vollstaendig wirksam
  werden.
- Wenn ein Raum nach manuellen Vorarbeiten spaeter nochmals mit
  `create_room_association` aufgebaut wird, kann die Integration eine andere
  freie `group_id` waehlen als zuvor. Wer bereits manuell mit einer festen
  `group_id` gearbeitet hat, sollte diese beim Raumaufbau explizit mitgeben,
  um Mischzustaende zu vermeiden.
- Es kann notwendig sein, Fensterkontakte nach dem Aufbau des Raums ein paar
  Mal real zu betaetigen, also Fenster auf und wieder zu, damit ausstehende
  Konfigurationen wirklich bis in alle beteiligten Geraete hineinlaufen.
- Dabei sollte man nicht zu frueh von einem Fehler ausgehen oder die Geduld
  verlieren. `Config Pending` und die `Peers`-Diagnose helfen bei der
  Einordnung.
- Ein abschliessender Realtest ist immer sinnvoll: Fenster auf, Fenster zu,
  Solltemperatur aendern und pruefen, ob alle beteiligten Geraete wie erwartet
  reagieren.
