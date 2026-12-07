# Externer Raumfühler

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Externer Raumfuehler (virtuelles Wandthermostat)

Haengt ein Heizkoerperthermostat hinter einem Vorhang oder direkt am warmen
Heizkoerper, misst es zu hoch und regelt schlecht. Statt eines Offsets kann es
nach einem beliebigen Temperatursensor in Home Assistant regeln, z. B. einem
Thermometer auf dem Schreibtisch. Das ist **pro Thermostat waehlbar und
standardmaessig aus**.

![Raumfuehler waehlen](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/room-sensor.png)

Einschalten in der Wochenprogramm-Karte: Zeile „Regelung nach“ → *aendern* →
Sensor waehlen (Sensoren im selben Bereich stehen oben) → *Uebernehmen*. Oder
per Dienst:

```yaml
action: cul_max.set_external_temperature_sensor
data:
  entity_id: climate.thermostat_kinderzimmer
  sensor_entity_id: sensor.thermometer_kinderzimmer_temperatur  # leer = eigener Fuehler
```

So funktioniert es:

- Die Integration verknuepft das Thermostat mit einem virtuellen
  Wandthermostat und schickt ihm wie ein echtes Wandthermostat
  `WallThermostatControl` mit Ist- und Solltemperatur. Das Thermostat regelt
  dann nach dem gesendeten Ist-Wert.
- Jeder Raumfuehler bekommt einen eigenen virtuellen Wandthermostat – wie bei
  echten Wandthermostaten einer pro Raum. Thermostate mit demselben Fuehler
  teilen sich einen. Der erste hat die eigene Adresse + 1 (z. B. `123457`),
  weitere bekommen Adressen ab `A00000`. Ein Thermostat uebernimmt naemlich
  jedes Telegramm seines Wandthermostats, auch wenn es an ein anderes
  Thermostat adressiert ist.
- Nur Telegramme an den ersten virtuellen Wandthermostat bestaetigt der CUL
  selbst. Wird an einem Thermostat eines weiteren Raums am Rad gedreht,
  wiederholt es seine Meldung an den Wandthermostat ein paar Mal (harmlos).
- Gesendet wird bei Aenderungen ab 0,5 K (hoechstens alle 3 min, mit
  Standard-Sendebudget alle 5 min), bei einem neuen Sollwert und sonst
  regelmaessig (erweitertes Sendebudget alle 8 min, Standard alle 20 min). Jede
  Meldung weckt das Thermostat und muss bestaetigt werden – deshalb nicht
  oefter als noetig; Heizkoerper reagieren ohnehin traege.
- Eine fallende Temperatur geht in Schritten von hoechstens 1 °C raus, damit
  das Thermostat einen starken Abfall nicht fuer ein offenes Fenster haelt.
  Nach dem Lueften hinkt der Wert deshalb ein paar Minuten hinterher.
- Das Wochenprogramm bleibt auf dem Thermostat: mitgeschickt wird der Sollwert
  laut Profil, ausser er wurde seit dem letzten Schaltpunkt geaendert (in Home
  Assistant oder am Drehrad). Bei offenem Fenster wird nie die
  Fenster-offen-Temperatur als Sollwert gesendet.
- Ist der Sensor nicht verfuegbar oder sein Wert aelter als 8 Stunden, wird
  nichts gesendet; das Thermostat regelt dann wieder nach seinem eigenen
  Fuehler. (Viele Sensoren, z. B. Zigbee-Thermometer, melden sich nur bei
  Aenderungen – bei gleichbleibender Raumtemperatur bleibt der letzte Wert
  gueltig.)
- Die Climate-Entitaet zeigt `external_temperature_sensor`,
  `external_temperature`, `external_temperature_status` (`active`, `waiting`,
  `unconfirmed`, `sensor_stale`, ...) und den Zeitpunkt der letzten Bestaetigung.
- Nur fuer Heizkoerperthermostate; Raeume mit echtem Wandthermostat brauchen es
  nicht. Jedes Thermostat mit externem Fuehler kostet bei Standard-Firmware
  einen spuerbaren Teil des Funkbudgets, daher nur dort einschalten, wo es
  noetig ist.
