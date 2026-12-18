# Entitäten und Diagnose

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Klima

Fuer Heizkoerper- und Wandthermostate:

- `climate`-Entitaet fuer Solltemperatur und HVAC-Modus
- Sensor „Ventiloeffnung“ in % (nur Heizkoerperthermostate, mit Verlauf)
- Sensor „Isttemperatur“ (vom Thermostat gemessen), z. B. als
  Temperatursensor eines HA-Bereichs
- `text`-Entitaet fuer Wochenprofile
- `number`-Entitaeten fuer Komfort-/Tagtemperatur, Eco-/Nachttemperatur,
  Fenster-offen-Temperatur und Fenster-offen-Dauer, Temperatur-Offset,
  Minimal- und Maximaltemperatur sowie Boost- und Ventilwerte; „unbekannt“, solange die
  Integration den Wert nicht geschrieben hat (das Geraet kann ihn nicht
  melden)
- `button`-Entitaeten fuer `Save Configuration` und `Discard Draft`
- optionale Lovelace-Karte fuer eine kompakte Wochenplan-Ansicht

Hinweis zur Sollwert-Semantik:

- Eine Solltemperatur-Aenderung respektiert den aktuellen MAX!-Modus jetzt
  moeglichst weit. Wird die Temperatur im `auto`-Betrieb geaendert, bleibt das
  Geraet aus Sicht der Integration im automatischen Kontext, statt sofort hart
  auf `manual` zu wechseln.
- Fuer die Diagnose stehen an der `climate`-Entitaet zusaetzlich
  `mode_detail` und `mode_is_temporary` zur Verfuegung. Damit laesst sich
  besser erkennen, ob ein Thermostat gerade wirklich im normalen
  Wochenprogramm laeuft oder in einem temporaeren Geraetezustand steckt.

Rueckmeldung und Anzeige:

- Ein neuer Sollwert oder Modus wird sofort angezeigt. Das Attribut
  `command_status` zeigt dann `sending`, nach der Bestaetigung durch das Geraet
  `confirmed`. Die angezeigten Werte stammen dann aus dem ACK des Thermostats
  (Modus, Ventil, Solltemperatur), also aus dem tatsaechlichen Geraetezustand.
- Bleibt die Bestaetigung aus, steht `command_status` auf `failed`,
  `command_error` nennt den Grund, die Anzeige springt auf den letzten
  bestaetigten Wert zurueck und Home Assistant meldet einen Fehler.
  `command_requested` beschreibt den zuletzt gesendeten Befehl.
- `manual` mit 4,5 °C wird als HVAC-Modus `off` angezeigt. Beim Wechsel auf
  `heat` aus `off` wird die Komforttemperatur verwendet.
- Presets: `eco` und `comfort` stellen das Thermostat manuell auf seine Eco-
  bzw. Komforttemperatur (praktisch fuer Zeitplaner, die nur Presets schalten
  koennen), `boost` startet den Boost, `none` kehrt ins Wochenprogramm zurueck.
  Steht ein Thermostat manuell genau auf Eco- oder Komforttemperatur, zeigt
  es das passende Preset.
  Solange Eco- oder Komforttemperatur noch unbekannt sind (das Thermostat kann
  sie nicht melden), lehnt HA das Preset mit dem Hinweis ab, den Wert einmal
  auf der Geraeteseite zu setzen.
- Aenderungen am Wandthermostat (Drehrad, Modustaste) werden direkt aus dessen
  `SetTemperature`-Telegramm uebernommen.
- Wandthermostate haben ein `select` **Anzeige**: Soll- oder Ist-Temperatur im
  Display. Das Geraet meldet selbst, was eingestellt ist.


## Diagnose

Pro bekanntem Geraet zusaetzlich:

- `sensor` fuer `Last Seen`
- `sensor` fuer `Last Ack`
- `sensor` fuer `Last Command Success`
- `sensor` fuer `Last Time Sync`
- `sensor` fuer `Expected Week Profile Temperature`
- `sensor` fuer `Week Profile Validation`
- `sensor` fuer `Retry Count`
- `sensor` fuer zusammengefassten Kommunikationsstatus
- `sensor` **Empfangsstaerke** in dBm: wie gut der CUL das Geraet hoert,
  Mittel der letzten 10 Telegramme (Attribut `last_telegram`: das letzte).
  Etwa -60 bis -80 dBm ist gut; unter -90 dBm gehen Telegramme verloren, und
  das Geraet wird im Topologie-Bild markiert. Wie gut das Geraet den CUL hoert,
  melden MAX!-Geraete nicht – ein hoher `Retry Count` deutet darauf hin.
- `binary_sensor` fuer `Stale`, wenn ein Geraet zu lange keinen Funkkontakt hatte
- `binary_sensor` fuer `Config Pending`, wenn ausstehende Geraetekonfigurationen noch nicht zugestellt wurden

Integrationsweit zusaetzlich:

- `binary_sensor` fuer `Pairing Mode`, wenn das Anlernfenster gerade offen ist

Auf der Integrations- und Geraeteseite werden kritische Zustaende ausserdem
bereits in der Modellbezeichnung zusammengefasst, z. B.:

- `MAX! ShutterContact · discovered`
- `MAX! HeatingThermostat · pending config`

Wichtige Diagnoseattribute an den Entitaeten:

- `group_id`
- `linked_partners`
- `peer_names`
- `peer_labels`
- `is_paired`
- `pairing_state`
- `pending_config`
- `config_pending`
- `last_command`
- `last_time_sync_at`
- `last_reported_time`
- `expected_week_profile_temperature`
- `week_profile_validation`
- `week_profile_validation_reason`
- `actual_target_temperature`
- `temperature_delta_to_expected`
- `window_open_active`
- `open_window_partners`
- `open_window_partner_names`
- `pending_queue_type`
- `pending_queue_length`
- `pending_queue_current`
- `pending_queue_attempts`
- `pending_queue_last_error`
- `pending_queue_next_attempt_at`
- `supported_partner_types`

Fuer ausstehende Konfigurationsschritte werden zusaetzlich Queue-Metadaten
angezeigt. Damit ist auf einen Blick erkennbar, ob eine Pending-Konfiguration
noch aktiv abgearbeitet wird, welcher Schritt gerade vorne in der Queue steht
und wann der naechste Retry versucht wird. Klima-Queues werden nach Homegear-
Vorbild im Hintergrund weiter aufgenommen, auch wenn der erste Versuch nicht
vollstaendig durchging.

`Week Profile Validation` ist eine Best-Effort-Diagnose und kein echtes
Readback vom Geraet. Die Entitaet bewertet den aktuellen Zustand aus
Wochenprofil, aktuellem Sollwert, Betriebsmodus, Fensterstatus und
`Config Pending`, zum Beispiel als:

- `likely_applied`: aktueller Sollwert passt zum erwarteten Wochenprofil
- `pending`: Profil oder andere Klimakonfiguration ist noch nicht vollstaendig zugestellt
- `window_open`: ein verknuepfter Fensterkontakt ist offen
- `manual_override` / `temporary_override` / `boost`: das Geraet laeuft gerade nicht rein nach Wochenprogramm
- `mismatch`: erwarteter Profilwert und tatsaechlicher Sollwert passen nicht zusammen
- `unknown`: es gibt noch nicht genug Informationen fuer eine belastbare Aussage

Zusaetzlich gibt es eine Diagnose-Entitaet `Pairing State`.

Bedeutung der Pairing-Zustaende:

- `paired`: Das Geraet wurde sauber ueber den Pairing-Prozess dieser
  Integration angelernt.
- `discovered`: Das Geraet wurde bereits per Funk gesehen, ist aus Sicht der
  Integration aber noch nicht wirklich neu gepairt. Das ist typisch bei
  Migrationen von einem alten MAX! Cube oder einem anderen Setup.
- `virtual`: Ein von der Integration angelegtes virtuelles Geraet.
