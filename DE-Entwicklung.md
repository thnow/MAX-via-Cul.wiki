# Entwicklung

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Zielbild

Die Integration ist auf einen robusten Alltagseinsatz mit alter, aber
weiterhin sehr brauchbarer MAX!-Hardware ausgelegt. Der Schwerpunkt liegt auf
lokaler Kommunikation, nachvollziehbarer Diagnose und moeglichst viel Logik
direkt auf den Geraeten statt ausschliesslich in Home Assistant.


## Architektur

Die Integration verbindet sich per TCP mit dem CUL und nutzt den MAX!/MORITZ-Modus des CULFW.

Wichtige Eigenschaften:

- rein lokal: direkte Funkkommunikation ueber den CUL, ohne die eingestellte eQ-3-Software
- zentrale serielle Command-Queue fuer Schreiboperationen
- ACK-basierte Wiederholungen bei Konfigurations- und Steuerbefehlen
- priorisierte Queue: interaktive Befehle (Solltemperatur, Modus) ueberholen
  Hintergrundverkehr wie Zeitsynchronisation
- Sendekredit (1 %-Duty-Cycle) wird per `X` direkt vom CULFW gelesen statt
  geschaetzt; `LOVF` wird erkannt und das Paket erneut gesendet. Firmware mit
  mehr Sendezeit wird automatisch erkannt
- die Statusdaten in ACKs (Modus, Ventil, Solltemperatur) werden ausgewertet;
  die Climate-Entitaet zeigt einen Sollwert sofort an und meldet ueber
  `command_status` (`sending`/`confirmed`/`failed`), ob das Geraet ihn
  bestaetigt hat. Bei Fehlschlag wird auf den bestaetigten Wert zurueckgesetzt
- Auto-ACK im CULFW (`Za<eigene Adresse>`, wie FHEM): an die Zentrale
  adressierte Telegramme von Fensterkontakten und Wandthermostaten werden
  sofort bestaetigt; Aenderungen am Wandthermostat werden direkt uebernommen
- Pending-Config-Zustellung fuer schlafende MAX!-Fensterkontakte nach FHEM-/Homegear-Muster
- Persistenz aller bekannten Geraete und ihrer wichtigsten Topologie-Daten
- echte On-Device-Assoziationen statt reiner HA-in-the-loop-Automation
- kein automatisches WakeUp-Polling im Normalbetrieb, um Batterieverbrauch und
  Funklast niedrig zu halten


## Weitere Sprachen

Die Integration ist komplett auf Deutsch und Englisch. Wie man eine weitere
Sprache ergänzt (eine JSON-Datei plus ein Textblock pro Karte), steht in
[TRANSLATING.md](https://github.com/thnow/MAX-via-Cul/blob/main/TRANSLATING.md).


## Tests

Ein kleines Regressionstest-Paket fuer die wichtigsten Protokollpfade liegt
unter [tests/test_protocol.py](https://github.com/thnow/MAX-via-Cul/blob/main/custom_components/cul_max/tests/test_protocol.py).

Ausfuehren:

```bash
python3 custom_components/cul_max/tests/test_protocol.py -v
```

Abgedeckt sind aktuell unter anderem:

- FHEM-kompatible Kodierung der Wochenprofile
- Aufteilung von `ConfigWeekProfile` in die richtigen Teilpakete
- `SetTemperature`, `WakeUp` und `ShutterContactState` auf Byte-Ebene
- Parser-/Formatierungsregressionen rund um `24:00` und die letzte Tagestemperatur


## Bekannte Einschraenkungen

- Import stellt Topologie wieder her, ist aber noch kein vollstaendiger "Exact Restore"
- Hardwaretests haengen naturgemaess vom konkreten CULFW- und Geraeteverhalten ab


## Lizenz

Dieses Projekt soll, soweit mit den verwendeten Referenzen und der eigenen
Umsetzung kompatibel, unter der GNU General Public License, Version 3 oder
spaeter veroeffentlicht werden.

Die vollstaendige Lizenz liegt in [LICENSE](https://github.com/thnow/MAX-via-Cul/blob/main/custom_components/cul_max/LICENSE).


## Dank

Diese Integration waere ohne die Vorarbeit anderer Projekte in dieser Form kaum
entstanden. Viele Details des MAX!-Protokolls, zahlreiche praktische
Sonderfaelle und vor allem die robuste Behandlung alter eQ-3-Hardware liessen
sich erst sauber umsetzen, weil es mit FHEM und Homegear bereits zwei starke
Referenzen gibt.

Ein besonderer Dank geht daher an:

- das FHEM-Projekt und insbesondere die Module `10_MAX.pm` und
  `14_CUL_MAX.pm`, die bei Telegrammaufbau, Wochenprofilen, Zeitverhalten,
  Link-Logik und vielen Randfaellen eine enorme Hilfe waren
- Homegear, dessen Peer-, Queue- und Pending-Modell viele wertvolle Impulse
  fuer die robustere Umsetzung von Konfigurations- und Hintergrundablaeufen
  geliefert hat

In den ueberlassenen Referenzdateien sind unter anderem folgende
Autoren-/Copyright-Hinweise genannt:

- FHEM `10_MAX.pm` und `14_CUL_MAX.pm`:
  Matthias Gehre und Wzut, lizenziert unter der GNU General Public License,
  Version 2 oder spaeter
- Homegear `MAXCentral.cpp` und `MAXPeer.cpp`:
  `Copyright 2013-2019 Homegear GmbH`, lizenziert unter der GNU General Public
  License, Version 3 oder spaeter, zusaetzlich mit dokumentierter
  OpenSSL-Linking-Exception

Dieses Projekt ist eine eigenstaendige Home-Assistant-Integration, steht aber
ganz klar in einer Tradition freier Software, ohne die diese Umsetzung nicht
moeglich gewesen waere. Ziel ist es, die Integration, soweit kompatibel,
ebenfalls wieder unter einer aktuellen GPL zu veroeffentlichen und damit etwas
an diese offene Vorarbeit zurueckzugeben.
